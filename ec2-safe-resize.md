# Resizing an EC2 instance without surprises (the t2 → t3 Nitro trap)

Changing an instance type looks like a two-minute job: stop, pick a bigger type, start. Most of the time it is. The exception that catches people is crossing virtualization families, the classic being an older Xen-based type like `t2` to a Nitro type like `t3`. Get that wrong and the instance starts but never comes back on the network.

Here's the order I follow, and why each step is there.

## Why resize at all

Usually one of two reasons: an instance is running out of memory (OOM) and needs a bigger type, or it's oversized and costing money for capacity it never uses. Either way the move is the same, and so are the risks.

## The safe sequence

1. **Snapshot first.** Take an EBS snapshot (or an AMI) before touching anything. This is your rollback. It costs cents and it's the difference between "revert" and "rebuild".
2. **Deregister from load balancer target groups.** If the instance is behind an ALB/NLB, pull it out of its target groups first. Otherwise the load balancer spends the whole stop/start window health-checking a dead target and logging failures, and connections can hang mid-drain.
3. **Stop the instance.** A type change requires the instance to be stopped. Note that anything on instance-store/ephemeral volumes is lost on stop. EBS volumes persist.
4. **If you're crossing into Nitro, enable ENA.** Nitro instances need the Elastic Network Adapter. If the instance attribute `enaSupport` is off, a `t3`/`m5`/etc. will boot with no network. Set it while stopped (`modify-instance-attribute --ena-support`), and make sure the OS has the ENA and NVMe drivers. Current Amazon Linux and recent Ubuntu/RHEL ship them; very old or custom images may not.
5. **Change the instance type.**
6. **Start the instance.**
7. **Verify a clean boot.** Confirm the network is up (you can reach it / it reaches you), and that EBS volumes show up as NVMe devices as expected on Nitro. SSH in and check.
8. **Restart the application and verify the service**, not just the host. A running box with a dead app is still an outage.
9. **Re-register to the target groups** and wait for health checks to pass before considering it done.
10. **Confirm target health** is green across the group.

## The traps

- **ENA not enabled before a Nitro move.** The number-one cause of "it won't come back". The instance is fine; it just has no network. Enable ENA while it's stopped.
- **Public IP changes.** A plain public IP is reassigned on stop/start. If anything depends on the address, use an Elastic IP or DNS, not the raw public IP.
- **Stale PID / lock files.** Some apps refuse to start because a PID or lock file from the unclean stop is still there. Clear it as part of the restart, don't just retry the start.
- **Ephemeral data.** Instance-store data does not survive a stop. If the app keeps anything important there, move it to EBS first.
- **Health-check flap on re-register.** Give the app its warm-up time before you expect the target to go healthy, and set a sensible health-check grace period.

## Rollback

If the boot is bad: first try reverting the instance type to the original and starting again, which fixes most ENA/driver mismatches. If the volume itself is in a bad state, restore from the snapshot you took in step 1.

## Checklist

- Snapshot taken
- Instance deregistered from all target groups
- ENA enabled before any Xen to Nitro move, and OS has ENA/NVMe drivers
- Stopped, type changed, started
- Network and NVMe disks verified on boot
- Application restarted and service verified (stale PID/lock cleared)
- Re-registered and target health confirmed green
- Elastic IP / DNS used if the address matters

The resize itself is the easy part. The discipline is in draining traffic before you stop, enabling ENA before you cross into Nitro, and verifying the service, not just the host, before you call it done.
