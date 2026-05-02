# Controller — TransitionController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/TransitionController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/TransitionController.luau)

Implements the actual fade tweens for the **black-screen transition**.
Listens to [`TransitionService`](Service-TransitionService) and exposes the
same methods locally so client-only triggers don’t need a server round-trip.

## Constants

```
DISPLAY_ORDER         = 100   -- on top of all gameplay UI
DEFAULT_FADE_DURATION = 0.5
DEFAULT_HOLD_TIME     = 0
```

## API

| Method | Behaviour |
| --- | --- |
| `FadeIn(duration?)` | Tween a black `Frame` from `BackgroundTransparency = 1 → 0`. **Yields** until the tween completes. |
| `FadeOut(duration?)` | Inverse, also yields. |
| `PlayBlackScreen(duration, hold)` | `FadeIn(duration); task.wait(hold); FadeOut(duration)`. |

A single `ScreenGui` is created once at init under `PlayerGui` with
`DisplayOrder = DISPLAY_ORDER`, then reused for every transition.

## Pattern

Calling these from another controller lets you write linear code:

```lua
TransitionController:FadeIn(0.3)
-- screen is black; safely re-arrange world / teleport / load
TransitionController:FadeOut(0.3)
```
