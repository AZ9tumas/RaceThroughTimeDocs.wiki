# Controller — StarterPackController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/StarterPackController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/StarterPackController.luau)

Tiny controller that wires `PlayerGui.StarterPack.StarterCard` to the
DevProduct purchase prompt for the **Starter Pack** (`3540557146`).

When the click handler fires:

```lua
MarketplaceService:PromptProductPurchase(player, STARTER_PACK_PRODUCT_ID)
```

The actual reward — a Limited Historical Egg hatch and starter currency — is
granted server-side by the `OnGranted` handler in
[`ServerScriptService.Modules.DevProducts`](../src/ServerScriptService/Modules/DevProducts.luau)
once the receipt resolves.
