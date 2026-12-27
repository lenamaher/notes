# Zero-downtime AMI rolling refresh (and the first-boot cron trap)

Baking a fix into a golden AMI and rolling it out across an Auto Scaling group sounds routine, and most of it is. The part that bites you isn't the rollout mechanics. It's what the AMI quietly carries from the instance you baked it from, and what runs on first boot before your deployment does.

Here's the pattern I use, and the trap that cost me a debugging session.

## The rollout itself

The safe mechanics are well supported:

1. Bake a new AMI with the fix.
2. Create a new launch template version pointing at it.
3. Point the ASG at the new version and start an **instance refresh** with a healthy-percentage floor (for example, keep 90% in service) and a warm-up time that matches how long your app actually takes to pass health checks.
4. Let the ASG replace instances in waves, draining connections at the load balancer before each instance goes away.

If your health check genuinely reflects readiness, and not just "the port is open", this is zero-downtime. The load balancer never sends traffic to an instance that hasn't passed the check, and you never drop below your floor.

Warm pools are worth it if boot is slow: pre-initialized instances resume into service in seconds instead of minutes.

## The trap: what the AMI carries, and what runs first

The subtle failure isn't in the refresh. It's in the AMI.

If you bake an AMI from a **running** instance without a reboot, the image captures that instance's live state, including application directories that were populated at runtime. That's fine until something on the new instance runs against those stale artifacts before your real deployment does.

The classic version: an `@reboot` cron (or a systemd unit, or user-data) starts the application on boot. On a genuinely fresh instance that's correct. But on an instance built from a dirty AMI, that start script runs against the **baked-in** copy of the app, the old one, before your deployment pipeline has laid down the new build and its config. The app comes up on stale artifacts, a flag the deploy was supposed to set is missing, and now you're looking at a "fixed" fleet that's still broken in a way that doesn't match your change.

It's nasty because everything looks right: the refresh succeeded, instances are healthy, your fix is in the AMI. The problem is ordering. First-boot automation won the race against your deployment.

## Two fixes that stick

**1. Bake clean.** Build golden AMIs from a clean base, not from a live production instance. If you must snapshot a running box, stop the application and clear its runtime/working directories first so the image doesn't carry a populated copy of the app.

**2. Gate first-boot automation on a deploy marker.** Don't let an `@reboot` job start the app unconditionally. Have your deployment write a marker (a file, an SSM parameter, a tag) once it has finished laying down the current build, and make the boot script check that marker before starting anything. First boot then does nothing until the real deployment has run.

One caution on the marker approach: if you use warm pools, make sure the gate doesn't block a warm instance from resuming into service. A warm instance has already been initialized, so a naive "wait for deploy" check can wrongly hold it. Scope the gate to genuine first boots.

## Checklist

- AMI baked from a clean base, or app stopped and working directories cleared before snapshot
- Health check reflects real readiness, not just an open port
- Instance refresh has a sensible healthy floor and a warm-up time that matches real startup
- Connection draining enabled at the load balancer
- First-boot automation gated so it can't start the app on stale artifacts
- Warm pool resume path verified against the gating logic
- Rollback plan: previous launch template version retained so you can refresh back

None of this is exotic. But the gap between "the fix is in the AMI" and "the fix is actually running" is exactly where a zero-downtime rollout can quietly ship a still-broken fleet.
