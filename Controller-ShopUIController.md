# Controller — ShopUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/ShopUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/ShopUIController.luau)

Drives the **Robux / Gems** shop (legacy `PlayerGui.UI_Shop`). Buttons are
mostly thin wrappers around `MarketplaceService:PromptProductPurchase` /
`PromptGamePassPurchase`.

## Sections

| Section | Notes |
| --- | --- |
| `ExclusiveEgg` | x1 / x4 / x10 hatches — DevProduct ids in code (`TODO` markers) |
| `GrandmasterPack` | Bundle DevProduct |
| `StarterPack` | Wired to DevProduct `3540557146` (also handled by [`StarterPackController`](Controller-StarterPackController)) |

Use the [`MonetizationService`](Service-MonetizationService) `Passes` /
`DevProducts` tables instead of hard-coding new ids in this file.

## Top-bar mirror

`Store.Top.Cash.Count` and `Store.Top.Gems.Count` mirror the
[`CurrencyUIController`](Controller-CurrencyUIController) labels so the
player sees their balance while shopping.

## Refresh trigger

`UpdateShopUI()` re-pulls `UIController:GetData()` whenever `DataReady` fires.
