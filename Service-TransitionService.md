# Service — TransitionService

**File:** [`src/ServerScriptService/Services/TransitionService.luau`](../src/ServerScriptService/Services/TransitionService.luau)

Server-side trigger for **black-screen transitions**. Used by services that
need a dramatic cut (egg reveals, world teleports, cutscenes).

## API

| Method | Purpose |
| --- | --- |
| `PlayBlackScreen(player, duration, holdTime)` | Fade in → hold → fade out |
| `PlayBlackScreenAll(duration, holdTime)` | Same, broadcast to every player |
| `FadeIn(player, duration)` | Fade to black and stay |
| `FadeOut(player, duration)` | Fade from black to clear |

## Client signals

`PlayBlackScreen`, `FadeIn`, `FadeOut` — implemented by
[`TransitionController`](Controller-TransitionController).

> The client controller also exposes the same methods for **client-only**
> transitions that don’t need a server round-trip — prefer those when the
> trigger is local (e.g. opening a settings panel).
