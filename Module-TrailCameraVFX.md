# Module — TrailCameraVFX

**File:** [`src/ReplicatedStorage/Modules/TrailCameraVFX.luau`](../src/ReplicatedStorage/Modules/TrailCameraVFX.luau)

Client-side **cinematic camera** that plays when the Trail VFX activates during
a track run. Owns `workspace.CurrentCamera` for the duration of the sequence,
then hands it back. [`TrackController`](Controller-TrackController) checks
`TrailCameraVFX.IsActive()` every frame and skips its own CFrame write when
this module is in control.

## Camera ownership model

Rather than mutating the existing `CurrentCamera`, this module:

1. Creates a new `TrailVFXCamera` `Camera` instance seeded with the outgoing
   camera's exact CFrame (no visual pop).
2. Sets `workspace.CurrentCamera = TrailVFXCamera`.
3. Drives the new camera every `RenderStepped` tick.
4. On deactivate, re-promotes the pre-run `CurrentCamera` and destroys
   `TrailVFXCamera`.

This mirrors the pattern used by `DimensionCrackVFX` and keeps each
camera-owning system independently debuggable.

## Phases

All durations are configurable via [`TrackRunVFXConfig`](Module-TrackRunVFXConfig).

| Phase | Config key | Description |
| --- | --- | --- |
| **1 — InitialCameraTurn** | `TrailCameraInitialTurnPeriod` | Camera holds position; rotates so its LookVector matches the direction from the arena centre toward the TrackChar (away from the tangent view). |
| **2 — ReverseToCenter** | `TrailCameraReverseToCenterPeriod` | Camera dollies backward to `(centre.X, originalY, centre.Z)` while continuing to face the runner. |
| **3 — FaceDown** | `TrailCameraFaceDownPeriod` | Camera holds position at the arena centre and rotates to look straight down. |
| **4 — AscendReverse** | `TrailCameraAscendPeriod` | Camera "reverses" along its own `+LookVector` (world-space: straight up) by `TrailCameraAscendDistance` studs, revealing the full arena from above. |
| **5 — ReturnToCharacter** | `TrailCameraReturnPeriod` | Triggered explicitly by `RunReturnPhase`. Interpolates back to the in-run third-person tangent offset, ready for DimensionCrackVFX to take over. |

Each phase transition uses **cosine-eased** interpolation and captures the
actual end-CFrame of the previous phase so the sequence is robust to
frame-rate jitter.

A continuous subtle shake (from `TrackRunVFXConfig.GetContinuousRunShakeCFrame`)
is multiplied onto the final CFrame every frame to keep the track-run camera
shake alive during the cinematic.

## Public API

### `TrailCameraVFX.Activate(hrp, centerPosition)`

Starts the cinematic from phase 1. Creates `TrailVFXCamera`, seeds it from
the current `CurrentCamera`, registers the `RenderStepped` callback, and plays
`SoundHandler.Play("Phase12")`.

| Parameter | Type | Description |
| --- | --- | --- |
| `hrp` | `BasePart` | TrackChar's `HumanoidRootPart` — used to compute the centre→character look direction during phases 1 and 2. |
| `centerPosition` | `Vector3` | World position of the arena centre. Phase 2 dolly target. |

### `TrailCameraVFX.Deactivate()`

Stops the render loop, destroys `TrailVFXCamera`, restores
`workspace.CurrentCamera` to the camera captured at `Activate` time, clears
all internal state. Safe to call from any thread.

### `TrailCameraVFX.RunReturnPhase()`

Triggers Phase 5 (`ReturnToCharacter`) and **yields** until it completes.
Used by the `TrailVFX` object to hand the camera back to the chase view
immediately before `DimensionCrackVFX` takes over.

### `TrailCameraVFX.IsActive() -> boolean`

Returns `true` while any phase is in progress (phases 1–5).

### `TrailCameraVFX.GetShakeCFrame(t, distanceTraveled) -> CFrame`

Delegates to `TrackRunVFXConfig.GetContinuousRunShakeCFrame` so the TrailVFX
object can also apply the shake to the tangent chase camera when this cinematic
is *not* active (using `TrailCameraVFX.ShakeIntensity`).

### `TrailCameraVFX.ShakeIntensity` (writable number)

The current shake multiplier. Written by the `TrailVFX` update loop so the
cinematic and the tangent camera share the same ramped shake intensity.

### `TrailCameraVFX.Phase` (frozen table)

Named phase constants: `InitialCameraTurn`, `ReverseToCenter`, `FaceDown`,
`AscendReverse`, `ReturnToCharacter`, `Finished`. Safe to compare against
`currentPhase` from outside the module.

## Internal state

| Variable | Description |
| --- | --- |
| `isActive` | Whether the cinematic is running. |
| `trailCamera` | The `TrailVFXCamera` Camera instance. |
| `previousCamera` | Saved `CurrentCamera` from before activation. |
| `trackCharHRP` | Snapshot HRP BasePart for live character tracking. |
| `arenaCenter` | Snapshot centre position. |
| `currentPhase` | Active phase name (from `Phase` table). |
| `phaseElapsed` | Seconds elapsed in the current phase. |
| `phaseStartCFrame` | Camera CFrame at the start of the current phase. |
| `ascendStartY` | World Y captured at the start of phase 4 for rise calculation. |
| `returnPhaseCompleted` | `BindableEvent` fired when phase 5 finishes; allows `RunReturnPhase` to yield. |

## Related

* [Module-TrackRunVFXConfig](Module-TrackRunVFXConfig) — all phase durations
  and shake parameters.
* [Controller-TrackController](Controller-TrackController) — checks
  `IsActive()` to surrender camera ownership.
* [Module-DimensionCrackVFX](Module-DimensionCrackVFX) — triggers
  `RunReturnPhase` before activating the dimension-crack camera.
* [Module-SoundHandler](Module-SoundHandler) — plays `"Phase12"`.
