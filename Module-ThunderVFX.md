# Module — ThunderVFX

**File:** [`src/ReplicatedStorage/Modules/ThunderVFX.luau`](../src/ReplicatedStorage/Modules/ThunderVFX.luau)

Client-side **dry thunderstorm** composer. Provides three independent
primitives — lightning bolts, fog, and sky — that are combined by the
[`ThunderVFX` VFX object](Module-VFXObjects) to produce the in-run storm effect.
There is intentionally **no rain** — the aesthetic is a dry electrical storm.

## Public API

### `ThunderVFX.CreateThunder(origin, target, opts?)`

Spawns one procedural lightning bolt from `origin` to `target`.

**Bolt geometry** uses recursive midpoint-displacement — a classic jagged-line
algorithm:
1. Start with the straight segment `origin → target`.
2. Subdivide: for each segment, push the midpoint perpendicularly by a
   random amount whose magnitude halves each iteration (`DisplacementFalloff`).
3. Repeat for `SubdivisionIterations` passes, yielding `2^n + 1` vertices.
4. Optionally fork `BranchCount` secondary branches off random midpoints,
   each one at a random lateral angle, biased downward toward `target`.

Each segment is rendered as an anchored `Cylinder` part (neon white, no
collision). Parts are scheduled via `TweenService` to fade out then
`Debris:AddItem` themselves.

A full-screen white `Frame` flash (`DisplayOrder = 80`, `ThunderFlashGui`)
pulses alongside the bolt.

All tunable defaults come from `TrackRunVFXConfig.ThunderStrike`.

#### Options table

| Key | Default (from config) | Description |
| --- | --- | --- |
| `thickness` | `BoltThickness` | Cylinder diameter (studs). |
| `color` | `BoltColor` | White. |
| `material` | `BoltMaterial` | `Neon`. |
| `branchCount` | `BranchCount` | Secondary forks. |
| `iterations` | `SubdivisionIterations` | Midpoint-displacement passes. |
| `flash` | `true` | Whether to fire the screen flash. |
| `lifetime` | `BoltLifetime` | Seconds bolt stays fully visible. |
| `fadeTime` | `BoltFadeTime` | Seconds to fade out after `lifetime`. |
| `flashIntensity` | `FlashIntensity` | 0–1 brightness of screen flash. |
| `flashFadeTime` | `FlashFadeTime` | Seconds for flash to fade. |

---

### `ThunderVFX.SetFog(intensity)`

Tweens `Lighting.FogStart`, `FogEnd`, and `FogColor` toward the storm
preset at the given `intensity` (0–1). Calling with `intensity = 0` tweens
back to the saved pre-storm values captured on the first non-zero call.

Config keys: `TrackRunVFXConfig.ThunderFog` (`FogStartMin/Max`, `FogEndMin/Max`,
`FogColor`, `TweenDuration`).

---

### `ThunderVFX.SetCloudy(enabled)`

Clones the children of `ReplicatedStorage[ThunderCloudy.AssetsFolderName]`
into `Lighting` when `enabled = true`, and removes the clones when `false`.
The folder ships with a `CloudySky` `Sky` instance; additional post-processing
effects can be added to the same folder without code changes.

Idempotent — repeated calls with the same value are no-ops.

---

### `ThunderVFX.StartStrikeLoop(getOrigin, getTarget)`

Calls `CreateThunder` every `ThunderStrike.Interval` seconds using the
accessors `getOrigin()` and `getTarget()` to retrieve the live positions.
Accessors are called fresh each tick so the bolt always targets the runner's
current position even as they orbit.

Internally stores the `task.spawn` coroutine; only one loop runs at a time.

### `ThunderVFX.StopStrikeLoop()`

Cancels the loop coroutine spawned by `StartStrikeLoop`.

### `ThunderVFX.Teardown()`

Stops the loop, restores fog (`SetFog(0)`), disables cloudy sky
(`SetCloudy(false)`), destroys the `ThunderBolts` workspace folder, and
destroys the flash `ScreenGui`.

## Internal state

| Variable | Description |
| --- | --- |
| `boltsFolder` | Workspace `Folder` that parents all bolt `Part` groups. Recreated on demand. |
| `cloudyClones` | Array of cloned instances currently parented to `Lighting`. |
| `savedFog` | Captured `{FogStart, FogEnd, FogColor}` before the first `SetFog` call. |
| `strikeLoopThread` | Active coroutine for `StartStrikeLoop`. |
| `flashGui` / `flashFrame` | Persistent `ScreenGui` / `Frame` for screen flash; created on first use. |

## Integration with VFX system

The `ThunderVFX` **VFX object** (in `VFXObjects/ThunderVFX.luau`) wraps this
module. On `Activate` it calls `SetCloudy(true)`, `SetFog(1)`, and
`StartStrikeLoop`. On `Deactivate` it calls `Teardown`. The
`DimensionCrackVFX` object asks its sibling `ThunderVFX` to deactivate before
firing the single massive cinematic bolt (so the storm stops the moment the
dimension-crack takes over).

## Related

* [Module-TrackRunVFXConfig](Module-TrackRunVFXConfig) — all numeric tuning.
* [Module-DimensionCrackVFX](Module-DimensionCrackVFX) — calls `CreateThunder`
  directly for the pre-crack massive bolt.
* [Module-SoundHandler](Module-SoundHandler) — `"ThunderStrike"` /
  `"MassiveThunderStrike"` sounds played here.
