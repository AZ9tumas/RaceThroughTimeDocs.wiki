# Controller — UIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/UIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/UIController.luau)

The **central coordinator** for the player UI. It owns:

* the cached `data` snapshot most other controllers read from,
* references to every top-level UI frame in `PlayerGui` (`UI.Shop`,
  `UI.Inventory`, `UI.PetModal`, `UI.Merge`, `UI.Trading`, `UI.Settings`, …),
* state flags consumed by other controllers (`IsRequestingTrack`,
  `IsPlayerNearGate`, …).

## Cached data API

* `GetData() -> table` — last `DataReady` snapshot received from the server.
* `SetData(newData)` — overwrite the cache and fire local consumers. Called
  by [`InitUI`](Bootstrap-InitUI) and the `DataService.DataReady` listener.
* `ResetTrackDebounce()` — released by `TrackService.TrackEnded`.

## State flags

| Flag | Meaning |
| --- | --- |
| `IsRequestingTrack` | `RequestStartRun` has been sent but `TrackStarted` has not yet returned. Used by `RunButtonUIController` to hide the Run button. |
| `IsPlayerNearGate` | Updated by a heartbeat sweep that checks the player’s distance to the closest `Track_Gate` in the current world. |

## What lives here vs. specialised controllers

`UIController` only handles **navigation glue** and the data cache. Per-frame
rendering is delegated:

* Inventory grid → [`InventoryUIController`](Controller-InventoryUIController)
* Merge math → [`PetModalUIController`](Controller-PetModalUIController)
* Daily rewards → [`DailyRewardsUIController`](Controller-DailyRewardsUIController)
* etc.

If you’re tempted to add new game logic here, push it into a dedicated
controller instead.
