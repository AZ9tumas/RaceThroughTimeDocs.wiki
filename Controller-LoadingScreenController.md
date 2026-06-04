# Controller — LoadingScreenController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/LoadingScreenController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/LoadingScreenController.luau)

Owns the **white loading frame** (`PlayerGui.Loading.WhiteFrame`) shown during
initial game load. Also bridges server-driven `LoadingScreenService` signals to
the client, including forwarding black-screen transition requests to
[`BlackScreenTransitionController`](Controller-BlackScreenTransitionController).

## Boot sequence

```
On join: LoadingFrame is fully opaque (set by source GUI)

[Wait until BOTH conditions are true]
  IsAssetsReady  ← AssetLoaderController fires SetAssetsReady()
                   → also calls DataService:SignalReady() to tell the server
                      the client is loaded
  IsDataReady    ← DataService.DataReady signal arrives with player data

[Both true]
  → SetData on UIController
  → UpdateAllDisplays on CurrencyUIController, DailyRewards, Shop, WorldUI
  → FadeOut over FADE_OUT_TIME (0.5 s)
```

`AutoHideThread` is a guard task that auto-hides after a maximum window so a
missed signal can never leave the player stuck on the loading screen.

## API

| Method | Description |
| --- | --- |
| `SetDataReady(data)` | Marks data as ready with the received player data. Calls `TryCompleteLoading`. |
| `SetAssetsReady()` | Marks assets ready and calls `DataService:SignalReady()`. |
| `IsLoadingComplete() -> bool` | Returns `true` when both `IsDataReady` and `IsAssetsReady`. |
| `ShowLoadingScreen()` | Fades in `WhiteFrame`. |
| `HideLoadingScreen()` | Fades out `WhiteFrame`. |

## Server-driven shows (`KnitStart` signal connections)

| Signal | Action |
| --- | --- |
| `LoadingScreenService.ShowLoadingScreen(duration?)` | Cancels any pending `AutoHideThread`, fades in. If `duration > 0`, schedules auto-hide after that many seconds. |
| `LoadingScreenService.HideLoadingScreen()` | Cancels pending `AutoHideThread`, fades out. |
| `LoadingScreenService.BlackScreenTransition(holdDuration)` | Delegates to `BlackScreenTransitionController:Play(holdDuration)`. |

## Tween constants

| Constant | Value |
| --- | --- |
| `FADE_IN_TIME` | `0.5` s |
| `FADE_OUT_TIME` | `0.5` s |

## Related

* [Controller-BlackScreenTransitionController](Controller-BlackScreenTransitionController) — receives `BlackScreenTransition` signals.
* [Controller-AssetLoaderController](Controller-AssetLoaderController) — calls `SetAssetsReady()`.
* [Service-LoadingScreenService](Service-LoadingScreenService) — server side; fires signals.
* [Service-DataService](Service-DataService) — fires `DataReady`; receives `SignalReady`.
