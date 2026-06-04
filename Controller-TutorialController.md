# Controller — TutorialController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/TutorialController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/TutorialController.luau)

Renders the tutorial. [`TutorialService`](Service-TutorialService) is the
single source of truth for *which* step is active; this controller only
draws it. All step content (messages, pointer kinds, counters) is read from
`ReplicatedStorage.Configs.TutorialSteps` — adding or removing steps requires
no changes here.

## UI construction (`BuildUI`)

Called in `KnitInit`. Builds all tutorial UI **from scratch** (no pre-existing
tutorial primitives in the hierarchy). All elements are parented to a single
`ScreenGui` named `TutorialUI` (`DisplayOrder = 50`, `ResetOnSpawn = false`).

| Element | Description |
| --- | --- |
| `Panel` (Frame) | Top-centre gradient message banner. Animated pop-in via `UIScale` tween on first show. |
| `Counter` (Frame) | Progress pill below the banner (`"X / target"` format). Hidden when step has no counter. |
| `UIPointer` (TextLabel) | 2D glyph arrow (`▼` / `▲`) placed over the on-screen UI target. Bobs sinusoidally. |
| `TutorialWorldPointer` (BillboardGui) | Billboard arrow hovering above a world-space target (orb, egg stand, gate). Parented directly to `PlayerGui` (not nested inside `ScreenGui`). |
| `Confetti` (Frame) | Full-screen confetti layer; confetti pieces are spawned as child Frames during `celebrate()`. |

All UI helpers (`addCorner`, `addGradient`, `addStroke`) read from
`TutorialTheme` for colours, radii, and stroke widths.

## Step rendering (`ShowStep`)

```lua
function TutorialController:ShowStep(stepId, payload?)
```

1. Resolves the step from `TutorialSteps.GetStep(stepId)`.
2. Sets `messageLabel.Text` (supports rich text; dynamic messages are
   functions in the config resolved via `resolveMessage`).
3. Calls `setCounter` — shows/hides the counter pill and sets initial text.
4. Runs `flashCash()` if `step.FlashCash` is set (step 12: cash reward).
5. Runs `celebrate()` if `step.Celebrate` is set (step 12: confetti + fanfare).
6. Restarts the render loop for the active pointer kind.

## Pointer types

| Kind | Mechanism |
| --- | --- |
| `WorldOrb` | Billboard over `nearestOrb()` (nearest star in `workspace.Stars`). |
| `WorldEgg` | Billboard over `nearestEggRoot()` (nearest `EggRoot` in world egg stands). |
| `WorldTrack` | Billboard over `nearestGate()` (nearest `Track_Gates.Gate_N` across all worlds). |
| `UIFuel` | 2D arrow above `NewUI.ActiveGameplay.Bottom.Fuel`. |
| `UIRun` | 2D arrow above `NewUI.Gameplay.Run.Run`. |
| `UIEquip` | 2D arrow above `NewUI.Frames.Inventory.RightPanel.Equip`. |
| `UICash` | 2D arrow below `NewUI.LeftSide.CoinsandGems.Coins`. |
| `None` | No pointer. |

World targets are re-scanned every 0.4 s (`lastWorldScan`) and cached in
`cachedEggRoot` / `cachedGate`. Orbs are re-resolved every frame.

## Beam (step 6 — egg stand guide)

When `step.Pointer.Kind == "WorldEgg"`, a `Beam` is built from the player's
`HumanoidRootPart` to the nearest `EggRoot` using `TutorialTheme.Beam`
properties. The beam is rebuilt lazily whenever the source/target attachment
parents become invalid (`ensureBeam(targetRoot)`). `clearBeam()` destroys all
beam instances on step change or teardown.

## Progress counter

`UpdateProgress(stepId, current, target)` — called via `TutorialService.StepProgress`.
Sets `counterLabel.Text = "current / target"` (formatted via
`TutorialSteps.FormatCommas`). Only updates if `stepId == currentStepId`.

A live **fuel listener** (`bindFuelListener`) connects to
`player.Stats.Fuel.Changed` so the step-9 counter stays smooth between server
pushes. Re-bound on `CharacterAdded`.

## Effects

| Effect | Trigger | Description |
| --- | --- | --- |
| `flashCash()` | `step.FlashCash` | `UIScale` pulse on the cash display (3 quick beats). |
| `celebrate()` | `step.Celebrate` | `SoundController:PlaySFX` fanfare + confetti burst + banner scale pop. |
| `nudge()` | `TutorialService.Nudge` | Stroke colour flash + panel horizontal shake (4 frames). |

## Teardown

`Teardown()` clears `currentStepId`, stops the render loop, clears the beam,
hides both pointer elements, and disables the `ScreenGui`.

## KnitStart

1. Connects `TutorialService.ShowStep`, `StepProgress`, `HideTutorial`, and
   `Nudge` signals.
2. Calls `bindFuelListener` and re-binds on `CharacterAdded`.
3. Calls `TutorialService:RequestSync()` to pull and render any already-active
   step so a client that connects late never misses the current state.

## Related

* [Service-TutorialService](Service-TutorialService) — server authority; sends all signals.
* [Controller-TrackController](Controller-TrackController) — notifies
  TutorialService of run start/end/cancel/overdrive via guarded helpers.
