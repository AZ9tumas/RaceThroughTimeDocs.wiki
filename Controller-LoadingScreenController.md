# Controller — LoadingScreenController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/LoadingScreenController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/LoadingScreenController.luau)

Owns the **white loading frame** (`PlayerGui.Loading.WhiteFrame`) and the
black-screen transition via
[`BlackScreenTransition`](../src/ReplicatedStorage/Modules/BlackScreenTransition.luau).

## Boot sequence

```
on join → loading frame is fully opaque (set by source GUI)
[wait until both]
   IsAssetsReady   ← AssetLoaderController fires LoadingComplete
   IsDataReady     ← DataService.DataReady arrives
[both true]
   Tween to transparent over FADE_OUT_TIME (0.5s)
```

`AutoHideThread` is a guard task that auto-hides the loading frame after a
maximum window so a missed signal can never leave the player stuck on the
loading screen.

## Server-driven shows

* `LoadingScreenService.ShowLoadingScreen(duration)` — fade in then auto-fade
  out after `duration`.
* `LoadingScreenService.HideLoadingScreen()` — immediate fade out.
* `LoadingScreenService.BlackScreenTransition()` — delegates to
  `BlackScreenTransition.Run()`.
