# Bootstrap — InitUI

**File:** [`src/StarterPlayer/StarterPlayerScripts/InitUI.luau`](../src/StarterPlayer/StarterPlayerScripts/InitUI.luau)

A **legacy bridge module** that pre-dates the controller-based architecture.
It exposes a `handler` table whose functions are invoked by old `RemoteEvent`
handlers (the ones still living under `ReplicatedStorage.RE`). Each handler
just forwards into the relevant Knit controller.

## Why it still exists

Some server scripts (mainly the older non-Knit ones in `ReplicatedStorage.RE`)
push UI updates by name, not via Knit. Rather than refactor all of them at
once, `InitUI` provides a stable surface so they can keep working while the
codebase migrates.

## Functions exposed

| Function | Forwards to |
| --- | --- |
| `UpdateDataOnClient(newData)` | `UIController:SetData`, plus refresh on Currency / DailyRewards / Shop / World UI |
| `UpdatePetsInventory()` | `InventoryUIController:UpdatePetsInventory` |
| `UpdateMergedUI(tier, type, world)` | `PetModalUIController:UpdateMergeUI` |
| `UpdateWorlds()` | `WorldUIController:UpdateWorlds` |
| `UpdateStar` / `UpdateFuelUI` / `UpdateCashUI` / `UpdateGemsUI` | `CurrencyUIController` setters |
| `UpdateShopUI` | `ShopUIController:UpdateShopUI` |
| `UpdateRewardsStatus` | `DailyRewardsUIController:UpdateRewardsStatus` |
| `ResetTrackDebounce` | `UIController:ResetTrackDebounce` |

It also installs a `__index` / `__newindex` metatable so that legacy code
reading or writing `handler.data` transparently calls `UIController:GetData()`
or `:SetData()`.

## Migration guidance

When touching a handler here, prefer to **delete the legacy `RemoteEvent`** in
favour of a proper Knit signal on the relevant service, and remove the
forwarding function from `InitUI`.
