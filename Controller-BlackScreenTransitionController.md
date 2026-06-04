# Controller — BlackScreenTransitionController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/BlackScreenTransitionController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/BlackScreenTransitionController.luau)

Owns the single **full-screen black-fade overlay** used across the game for
track-run transitions, dimension-crack end-of-run fades, loading hand-offs,
and world teleports. Designed around a one-state-machine / one-overlay
philosophy: any number of callers can request black screens concurrently and
the controller coalesces them into a single seamless animation.

## State machine

```
IDLE  ──Play()──▶  WAVE_IN  ──▶  HOLD  ──▶  WAVE_OUT  ──▶  IDLE
                                  │
                              Play() extends
                              HoldEndTime
```

| State | Description |
| --- | --- |
| `IDLE` | Overlay is transparent / hidden. |
| `WAVE_IN` | Tweening `BackgroundTransparency` from 1 → 0 over `WAVE_IN_TIME` (0.15 s). |
| `HOLD` | Fully opaque; polling `tick() < HoldEndTime` every 0.05 s. |
| `WAVE_OUT` | Tweening from 0 → 1 over `WAVE_OUT_TIME` (0.15 s). |

The non-preemptive latch (`IsNonPreemptive`) is cleared **only** when the
overlay returns to `IDLE`.

## Public API

### `Play(holdDuration, preemptive?)`

Shows the overlay, holds for at least `holdDuration` seconds, then fades out.

**Coalescing rule**: if the controller is already active, the request only
updates `HoldEndTime` if the new end (`now + holdDuration`) is *later* than
the current end. The hold can only be extended, never shortened.

**Preemptive flag** (default `true`): passing `false` latches
`IsNonPreemptive = true` for the rest of the current black-screen session.
While the latch is on, `:Cancel()` is a no-op. The latch clears only on
full return to `IDLE`.

**Example (end-of-run):**
```
DC.Deactivate()         → Play(3.5, preemptive=false)  -- latches, HoldEnd = now+3.5
TrackController.OnEnd() → Play(0.8)                    -- shorter, ignored
Cancel()                → no-op (latch)
Result: 3.5 s continuous black
```

### `Cancel()`

Collapses `HoldEndTime` to `now`. The active `DoHold` loop picks this up on
its next 0.05 s tick and transitions immediately to `WAVE_OUT`. No-op when
`IsNonPreemptive` or `IDLE`.

### `WaitUntilBlack()`

Yields until the overlay is fully opaque (`State == "HOLD"`). Returns
immediately if already past `WAVE_IN`. Useful for callers that need to perform
visually disruptive work (camera teardown, character reparenting) under the
cover of the black screen.

## Overlay construction

The overlay is built lazily in `GetBlackFrame()`:

* `PlayerGui.BlackScreenTransitionGui` — `ScreenGui` with
  `DisplayOrder = 999`, `ResetOnSpawn = false`.
* `BlackFrame` — full-screen `Frame`, `BackgroundColor3 = (0,0,0)`,
  `BackgroundTransparency = 1`, `Visible = false`.

The `Frame` is reused across calls; it is never destroyed.

## Consumers

| Consumer | Call | Reason |
| --- | --- | --- |
| `DimensionCrackVFX.Deactivate` | `Play(2 s, preemptive=false)` | Slow non-cancellable end-of-run fade. |
| `TrackController.OnTrackEnded` | `Play(1.5 s)` | Short preemptive end-of-run cover. |
| `LoadingScreenController` | Forwarded from `LoadingScreenService.BlackScreenTransition` | Server-driven world teleports. |
| `MonetizationController` | `Play(...)` | Gamepass purchase transition. |

## Related

* [Controller-LoadingScreenController](Controller-LoadingScreenController) —
  forwards server `BlackScreenTransition` signals here.
* [Controller-TrackController](Controller-TrackController) — calls
  `Play(TRACK_END_LOADING_DELAY)` on run end.
* [Module-DimensionCrackVFX](Module-DimensionCrackVFX) — calls
  `Play(..., preemptive=false)` for the cinematic fade.
