# Controller — ShopUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/ShopUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/ShopUIController.luau)

Drives the in-game **Robux / Gems shop** (`NewUI.Frames.Store`). Buttons are
thin wrappers around `MarketplaceService:PromptProductPurchase` /
`PromptGamePassPurchase` using IDs fetched from
[`MonetizationService`](Service-MonetizationService) via the shared
`PromptDevProduct(productKey)` helper.

## UI hierarchy

The controller resolves references from `NewUI.Frames.Store` during `KnitInit`.
Each interactive element is stored in the `UI` table under its logical section:

```
Store
├── Top
│   ├── Close  (Button)
│   ├── Coins  (balance display)
│   └── Gems   (balance display)
└── [section frames auto-discovered by LayoutOrder]
    ├── ExclusiveEgg / GrandmasterPack / StarterPack
    ├── Passes[]      – one entry per gamepass frame
    ├── Potions[]     – one entry per potion frame
    ├── Gems{}        – LargeGemPack, 40K, 125K, 425K
    └── Codes         – TextBox + RedeemButton
```

## Sections

| Section | Wiring state | Notes |
| --- | --- | --- |
| `ExclusiveEgg` | `TODO` — DevProduct IDs not yet set | x1 / x4 / x10 hatches |
| `GrandmasterPack` | `TODO` — DevProduct ID not yet set | Bundle |
| `StarterPack` | Wired to DevProduct `3540557146` | Also handled by [`StarterPackController`](Controller-StarterPackController) |
| `Passes` | Auto-discovered by LayoutOrder | One `{ Buy, Gift, GamePassKey }` entry per gamepass frame |
| `Potions` | Auto-discovered by LayoutOrder | One `{ BuyRobux, BuyWGems, PotionKey }` per potion frame |
| `Gems.LargeGemPackBuy` | Wired to DevProduct `3533356279` | |
| `Gems.Gems1/2/3` | `TODO` | 40K / 125K / 425K gem packs |
| `Codes` | Wired | Calls `RedeemCodeService:RedeemCode(text)` |

> **Adding a new product ID**: register it in
> `MonetizationService`'s DevProducts / Passes table, then reference it by
> key via `PromptDevProduct(productKey)`. Never hard-code IDs in this file.

## Policy gating

Sections that sell paid random items (eggs, gem packs) should call
[`PolicyController:IsRestricted()`](Controller-PolicyController) before
showing the buy button to hide purchase UI for restricted accounts. The
server enforces the restriction regardless of UI state.

## Top-bar currency mirror

`Store.Top.Coins` and `Store.Top.Gems` labels mirror the player's live
balance. They are updated whenever `UpdateShopUI()` is called.

## `UpdateShopUI()`

No-op stub kept for compatibility with callers in `LoadingScreenController`,
`UIController`, and `InitUI`. All live currency updates are handled by
[`CurrencyUIController`](Controller-CurrencyUIController) via `DataReady`.

## Related

* [Service-MonetizationService](Service-MonetizationService) — DevProduct / pass ID registry.
* [Controller-PolicyController](Controller-PolicyController) — restriction checks.
* [Controller-CurrencyUIController](Controller-CurrencyUIController) — balance labels.
* [Controller-StarterPackController](Controller-StarterPackController) — StarterPack logic.
