# Module — DimensionCrackVFX (VFX Object)

**File:** [`src/ReplicatedStorage/Modules/VFXObjects/DimensionCrackVFX.luau`](../src/ReplicatedStorage/Modules/VFXObjects/DimensionCrackVFX.luau)

Threshold-gated [`VFXObject`](Module-VFXObjects) that activates the
**dimension-crack camera transition** — the climactic moment of a high-distance
run. Wraps the underlying `DimensionCrackVFX` module
(`ReplicatedStorage/Modules/DimensionCrackVFX.luau`) which owns the actual
camera, particle emitters, and black-screen fades.

## Role in the VFX chain

When the `PercentageOfTotal` threshold is crossed (default 55%, with a
`MinPercentage` guard of 75% so the effect only fires for substantial runs),
this object:

1. Clones the `TimeCrack` particle Part from `ReplicatedStorage.Assets.VFX`
   onto the TrackChar and immediately emits 30 particles.
2. Fires a **single massive lightning bolt** (`ThunderVFX.CreateThunder` with
   `TrackRunVFXConfig.ThunderMassiveStrike` options) from high above the runner
   down to their position, then plays `SoundHandler.Play("MassiveThunderStrike")`.
3. Waits `PreCrackDelay` seconds (brief dramatic pause).
4. Tells sibling `ThunderVFX` to deactivate (storm stops; this bolt is the
   in-fiction trigger).
5. Tells sibling `TrailVFX` to deactivate gracefully (runs
   `TrailCameraVFX.RunReturnPhase()` to hand camera back to the chase view).
6. Calls `DimensionCrackVFX.Activate()` — starts the slow black-screen fade
   into the overhead dimension-crack camera.

All of this is spawned in a **separate thread** via `task.spawn` so it never
yields the `RenderStepped` loop that called it.

## Update loop

While active, `Update(context)` scales the `"ShootingCircle"` particle
speed based on run progress:

```
speed = -10 × (distanceTraveled / projectedRunDistance × 100)
speed = min(speed, -1000)  -- hard cap
```

A negative speed drives particles inward/upward (implementation-defined by
emitter direction). At 100% distance the speed reaches −10,000.

### Deceleration phase

When `context.decelerating` is true, the speed is lerped from its
decel-start snapshot down to zero over `decelerationAlpha`, capped at 90%
(`rawAlpha / 0.90`) so particles appear fully frozen before the end-of-run
UI arrives.

### Still phase

When `context.still` is true, speed is hard-locked at zero.

## Lap boost

`OnLap()` forwards to `DimensionCrackVFX.TriggerLapBoost()` — a brief
particle burst whose intensity is configured via
`TrackRunVFXConfig.DimensionCrackLapBoostMultiplier` and
`DimensionCrackLapBoostDuration`.

## World-unlock VFX

`TriggerWorldUnlockVFX()` forwards to `DimensionCrackVFX.TriggerWorldUnlockVFX()`
— activates the `Stars` emitter group in the dimension-crack model.
Called by [`TrackController`](Controller-TrackController) when the
`EarlyWorldUnlock` signal fires.

## Deactivate

Calls `DimensionCrackVFX.Deactivate()` synchronously so the camera is
restored **before** `TrackController.OnTrackEnded` continues with its own
`ResetCamera()` call. Clears `_decelStartSpeed` and `_decelLastSpeed`.

## VFXObject interface

| Property/Method | Value |
| --- | --- |
| `Name` | `"DimensionCrack"` |
| `Enabled` | `true` |
| `Configuration` | `TrackRunVFXConfig.DimensionCrack` |
| `AlwaysOn` | `false` (threshold-gated) |
| `IsActive()` | `_active or DimensionCrackVFX.IsActive()` |

## Related

* [`Module-DimensionCrackVFX` (underlying module)](Module-TrackRunVFXConfig) — `ReplicatedStorage/Modules/DimensionCrackVFX.luau`
* [Module-TrailCameraVFX](Module-TrailCameraVFX) — `RunReturnPhase` called by sibling `TrailVFX` during hand-off.
* [Module-ThunderVFX](Module-ThunderVFX) — sibling asked to deactivate + direct call for the massive bolt.
* [Module-TrackRunVFXConfig](Module-TrackRunVFXConfig) — threshold, particle speed, camera and bolt parameters.
* [Module-SoundHandler](Module-SoundHandler) — `"MassiveThunderStrike"`.
* [Module-VFXObjects](Module-VFXObjects) — parent handler that owns this object.
