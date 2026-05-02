# Service — TrackVFXService

**File:** [`src/ServerScriptService/Services/TrackVFXService.luau`](../src/ServerScriptService/Services/TrackVFXService.luau)

Owns the **trail** and **cyberpunk aura** visual effects applied during track
runs. [`TrackService`](Service-TrackService) calls into this module on
`TrackStarted` / `TrackEnded`; clients see the effects via standard Roblox
replication.

## Templates

Cloned from `ReplicatedStorage.Assets.VFX`:

* `Trail` — Part with `Attachments "0"`, `"1"` and `Trail` instances.
* `CyberpunkAura` — R6 Model whose body parts host `ParticleEmitters` —
  attached to the same body parts on the player character.

## API

* `ApplyTrail(player)` — clones the trail part, parents attachments to
  `HumanoidRootPart`, names them `TrackTrailA0`/`A1`. Idempotent — checks for
  the named attachment before re-applying.
* `RemoveTrail(player)`
* `ApplyAura(player)` / `RemoveAura(player)` — copies emitters onto each body
  part listed in `AURA_BODY_PARTS`.
* `GrowTrailLifetime(player, t)` — grows the `Trail.Lifetime` over the run so
  the trail visibly lengthens at higher speeds.

`PlayerVFXState[userId] = { trailApplied, auraApplied }` is the per-player
flag set used to short-circuit double application.

## Related

* [Service-TrackService](Service-TrackService) — invokes apply/remove in its
  heartbeat tick.
