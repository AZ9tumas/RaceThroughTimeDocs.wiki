# Controller — TrackController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/TrackController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/TrackController.luau)

Drives the **track-running gameplay** entirely on the client. The server sends
kinematic params; this controller moves a client-only character clone
(`TrackChar`) along the arena arc, updates the live distance/progress UI,
manages all VFX objects, and signals the server at run end.

## TrackChar clone

On `TrackStarted`, the controller:

1. **Clones** the player's character into `TrackChar` (flips `Archivable` temporarily
   to allow cloning, strips all `BaseScript`s and the default `Animator`).
2. **Hides + anchors** the original `HumanoidRootPart`; mirrors the original's
   collision group to `"OriginalChar"` so it passes through `TrackChar`.
3. Attaches `AlignPosition` + `AlignOrientation` body movers (from
   `ReplicatedStorage.Assets.BodyMovers`) to `TrackChar.HumanoidRootPart`.
4. Switches the camera to `Scriptable` and captures its pre-run CFrame for the
   smooth entry blend.

On run end / cancel / stop, `TeardownTrackCharRun()` restores the original
character's transparency, collision group, and anchoring; destroys `TrackChar`.

## Run kinematics (received from `TrackService.TrackStarted`)

Two independent motion curves:

| Curve | Purpose | Parameters |
| --- | --- | --- |
| **Theoretical** | Drives distance counter | `initialSpeed`, `acceleration`, `maxSpeed`, `postRampAcceleration` |
| **Physical** | Drives body-mover speed | `physicalInitialSpeed`, `physicalAcceleration`, `physicalMaxSpeed`, `physicalPostRampAcceleration` |

Both use the same `rampDuration` and `totalTime`. `NormalizeTrackData()` fills
missing fields from `Stats` defaults so every downstream use is unconditional.

### Four-phase run model

| Phase | Trigger | Behaviour |
| --- | --- | --- |
| 1 — Ramp | `0 → rampDuration` | Theoretical + physical speed both accelerate from `initialSpeed`. |
| 2 — Cruise | `rampDuration → decelPhaseStart` | Both speeds continue to accelerate (post-ramp accel) up to their respective maxes. |
| 3 — Deceleration | `totalTime - decelPhaseDuration - stillPhaseDuration` | Physical speed lerps from its captured value down to `decelerationFinalSpeed`. Theoretical speed continues; distance still accumulates. |
| 4 — Still | `totalTime - stillPhaseDuration` | Physical speed held at `decelerationFinalSpeed`. `theoreticalSpeed` forced to `0`; distance **stops accumulating**. |

The `BindToRenderStep` loop fires `TrackService:RequestTrackEnd(DistanceTraveled, WorldUnlocked)`
once `ElapsedTime >= totalTime`.

### Polar-coordinate movement

Each frame:

```
angularVelocity = physicalSpeed / worldRadius
CurrentAngle   += angularVelocity × dt
x = center.X + radius × cos(CurrentAngle)
z = center.Z + radius × sin(CurrentAngle)
targetCFrame = CFrame.lookAt(pos, pos + tangent)
```

Body movers (`AlignPosition.Position`, `AlignOrientation.CFrame`) are updated
every frame on `TrackChar.HRP`. The anchored original HRP is also mirrored so
server-replicated followers (other players' view, server-attached effects)
track the correct position.

## VFX runtime (`VFXHandler`)

`ReplicatedStorage.Modules.VFXObjects` (`VFXHandler`) owns every in-run VFX.
`TrackController` drives it with a typed `VFXContext` snapshot:

* `VFXHandler:Init(context)` — called once on `TrackStarted`. Activates all
  `AlwaysOn` VFX immediately; queues the rest.
* `VFXHandler:Update(context)` — called every render step. Ticks active VFX;
  promotes queued ones whose threshold has been met.
* `VFXHandler:Deactivate(finalContext)` — called on run end/cancel. Tears
  down all VFX and prints a per-run activation analysis.

The context includes `distanceTraveled`, `elapsedTime`, `projectedRunDistance`,
`decelerating`, `decelerationAlpha`, `still`, `dt`, `trackChar`, `trackCharHRP`,
and `trackCenter`.

### VFX objects (activation order)

| VFX | `AlwaysOn` | Threshold key (`TrackRunVFXConfig`) |
| --- | --- | --- |
| NinjaAnimation | ✓ | — |
| RunningDust | ✓ | — |
| AfterImages | ✓ | — |
| Aura | — | `Aura.PercentageOfTotal` |
| Trail | — | `Trail.PercentageOfTotal` + `MinPercentage` guard |
| Thunder | — | `Thunder.PercentageOfTotal` + `MinPercentage` guard |
| DimensionCrack | — | `DimensionCrack.PercentageOfTotal` + `MinPercentage` guard |

`MinPercentage` is a guard on `projectedRunDistance / playerBestDistance` so
high-end effects only trigger for players who regularly travel far.

### Lap completion

When `CurrentAngle` crosses `startAngle + 2π × (lapCount + 1)`, `LapCount`
increments and `VFXHandler.DimensionCrack:OnLap()` applies a brief particle
boost.

### Progress bar and fire effects

The progress bar fill (`NewUI.Gameplay.Progress.CanvasGroup.Bar`) and the
`Visual_Track` neon glow + fire/smoke effects are updated every frame based on
`DistanceTraveled / unlockRequirement`:

* **< 50%** — no fire; neon glow only.
* **50 – 90%** — `Fire` (orange) + `Smoke` (dark gray), scaling with
  `intensityFactor`.
* **≥ 90%** — fire and smoke turn purple/indigo.

## Client-side lighting effects

Applied on run start, removed on run end via `TweenService`:

* `BlurEffect` (`TrackBlur`, size 0 → 6)
* `ColorCorrectionEffect` (`TrackColorCorrection`, saturation/contrast/brightness tweened in)
* `BloomEffect` (`TrackBloom`, intensity 0 → 0.8)

## UI surfaces driven

| Surface | Location | Content |
| --- | --- | --- |
| `DistanceCounter` | `PlayerGui.UI_LiveDistance` | `current / total (%)` |
| `Progress.CanvasGroup.Bar` | `NewUI.Gameplay.Progress` | `distanceTraveled / unlockRequirement` fill |
| `GlobalRunProgress` | `NewUI.Gameplay` | Multi-player indicators from `ReplicatedStorage.PlayerLaps` |
| `ActiveGameplay.Bottom.Skip` | `NewUI.ActiveGameplay` | Early-world-skip purchase prompt |
| `ActiveGameplay.Bottom.Cancel` | `NewUI.ActiveGameplay` | Cancel the current run (no rewards) |
| `Frames.FinalDistance` | `NewUI.Frames` | Post-run distance result popup |

`SafeGetHeadshot(userId)` is wrapped in `pcall`; failures fall back to a
placeholder so a thumbnail outage never errors the run UI.

## Public API

| Method | Used by |
| --- | --- |
| `IsOnTrack() -> bool` | `SprintController`, `PetController`, `RunButtonUIController` |
| `GetTrackData() -> table?` | misc UI consumers |
| `StopTrack()` | external force-stop path (same cleanup as `OnTrackEnded`) |

## Tutorial notifications

Four guarded helpers call into `TutorialService` (safe no-ops if absent):

* `notifyTutorialRunStarted()` — on `TrackStarted`.
* `notifyTutorialRunEnded()` — on normal `TrackEnded`.
* `notifyTutorialRunCancelled()` — when `trackData.cancelled` is true.
* `notifyTutorialOverdriveActivated()` — when overdrive fires.

## Cleanup

`BindToRenderStep` (`TrackController_Movement`) and `skipButtonConnection` are
torn down on every exit path to prevent leaks between consecutive runs.
`UIController:ResetTrackDebounce()` is called so the player can immediately
queue a new run.

## Related

* [Service-TrackService](Service-TrackService) — authoritative server side.
* [Service-LapService](Service-LapService) — `ReplicatedStorage.PlayerLaps`
  feeds the `GlobalRunProgress` indicators.
* [Service-TutorialService](Service-TutorialService) — receives run lifecycle
  notifications.
* [Controller-TutorialController](Controller-TutorialController) — consumes
  tutorial state that may hide/show run-related tutorial panels during a run.
