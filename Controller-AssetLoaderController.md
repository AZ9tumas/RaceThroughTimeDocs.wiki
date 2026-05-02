# Controller — AssetLoaderController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/AssetLoaderController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/AssetLoaderController.luau)

Handles the **boot-time loading screen** by waiting for two independent
conditions to both finish:

1. **Asset preload** — `ContentProvider:PreloadAsync` over every visual /
   audio asset returned by `CollectCriticalAssets`. Walks the `Worlds`,
   `Stars`, `Assets`, `PlayerGui`, and `StarterGui` trees once.
2. **Knit ready** — server has finished `Knit.Start()`, signalled by
   [`KnitClientInit`](Bootstrap-KnitClientInit) calling
   `OnKnitServicesReady()`.

When **both** are true the controller fires its local `LoadingComplete` signal
which [`LoadingScreenController`](Controller-LoadingScreenController) listens
for to fade the loading frame.

## Public API

* `OnKnitServicesReady()` — invoked by the boot script.
* `IsReady() -> bool`
* `GetProgress() -> number` (0..1) — used by the loading bar.
