# Service — LoadingScreenService

**File:** [`src/ServerScriptService/Services/LoadingScreenService.luau`](../src/ServerScriptService/Services/LoadingScreenService.luau)

Tiny utility service used by other services to ask the client to **show or
hide the loading frame** during world swaps, egg reveals, etc.

## API

| Method | Purpose |
| --- | --- |
| `ShowLoadingScreen(player, timeFrame?)` | Shows the loading frame for `timeFrame` seconds (default `0.2`). |
| `HideLoadingScreen(player)` | Force-hide. |
| `BlackScreenTransition(player)` | Convenience: forwards to [`TransitionService`](Service-TransitionService). |

## Client signals

`ShowLoadingScreen`, `HideLoadingScreen`, `BlackScreenTransition` — handled by
[`LoadingScreenController`](Controller-LoadingScreenController).

> Prefer [`TransitionService`](Service-TransitionService) for cosmetic
> fade-only transitions; this service is for the **white loading frame** that
> covers asset reloads.
