# Service — TrackVFXService

**File:** [`src/ServerScriptService/Services/TrackVFXService.luau`](../src/ServerScriptService/Services/TrackVFXService.luau)

Owns the server-side API for trail and cyberpunk aura VFX. Called by
[`TrackService`](Service-TrackService) on `TrackStarted` / `TrackEnded` to
apply or remove these effects on the player's original character.

> **Important:** As of the client-side VFX port, **all track-run VFX
> (Trail, Aura, AfterImages, NinjaAnimation, RunningDust, Thunder,
> DimensionCrack) are driven CLIENT-SIDE** by
> `ReplicatedStorage.Modules.VFXObjects` via [`TrackController`](Controller-TrackController).
> The `UpdateVFX` method is intentionally a **no-op** so it does not spawn
> legacy emitters on the original (now hidden) character.

## Templates

Cloned from `ReplicatedStorage.Assets.VFX`:

* `Trail` — Part with Attachments `"0"` and `"1"` plus `Trail` instances. On
  apply, the Part's attachments are re-parented into `HumanoidRootPart` and
  renamed `TrackTrailA0` / `TrackTrailA1`; all `Trail` children are
  re-linked and the shell Part is destroyed.
* `CyberpunkAura` — R6 Model whose body-part children host `ParticleEmitter`
  instances. On apply, each emitter is cloned onto the matching body part of
  the player's character and prefixed `TrackAura_`.

## API

| Method | Description |
| --- | --- |
| `ApplyTrail(player)` | Clones trail into `HumanoidRootPart`. Idempotent — skips if `TrackTrailA0` already exists. |
| `RemoveTrail(player)` | Destroys all `Trail` instances linked to `TrackTrailA0` and the two named attachments. |
| `ApplyAura(player)` | Copies emitters from each `AURA_BODY_PARTS` entry onto the character. Idempotent via `TrackAura_Glitch` check on `Head`. |
| `RemoveAura(player)` | Destroys all children prefixed `TrackAura_` from every body part. |
| `CleanupAllVFX(player)` | Calls `RemoveTrail` + `RemoveAura` and clears `PlayerVFXState[userId]`. |
| `UpdateVFX(player, ...)` | **No-op.** Kept for call-site compatibility. VFX updating is handled client-side. |

### Internal: `UpdateTrailLifetime(player, elapsedTime)`

Private helper (used only internally) that scales each active `Trail.Lifetime`
using values from `TrackRunVFXConfig`:

```
lifetime = clamp(TrailBaseLifetime + TrailGrowthRate × elapsedTime, base, max)
```

`AURA_BODY_PARTS` = `{ "Head", "Torso", "Left Arm", "Right Arm", "Left Leg", "Right Leg" }`.

## Client-side VFX runtime (reference)

All in-run VFX are now managed by `VFXObjects` (client module). See
[`Controller-TrackController`](Controller-TrackController) for the full VFX
lifecycle (`VFXHandler:Init` → `:Update` → `:Deactivate`). The six
threshold-gated VFX objects (in activation order) are:

1. **NinjaAnimation** — running animation overlay (always-on)
2. **RunningDust** — ground dust particles (always-on)
3. **AfterImages** — Sandevistan ghost trail (always-on)
4. **Aura** — cyberpunk particle aura
5. **Trail** — particle trail + ramping camera shake + cinematic camera
6. **Thunder** — lightning / fog / sky overcast
7. **DimensionCrack** — slow black-fade into overhead dimension-crack camera

Thresholds and camera parameters are configured in `TrackRunVFXConfig.luau`.

## Related

* [Service-TrackService](Service-TrackService) — calls `CleanupAllVFX` on run end.
* [Controller-TrackController](Controller-TrackController) — owns the full
  client-side VFX runtime via `VFXHandler`.
