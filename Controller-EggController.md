# Controller — EggController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/EggController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/EggController.luau)

Drives the **egg shop UI** and the in-world **proximity prompts** on each egg
stand. Communicates with [`EggService`](Service-EggService) for purchases and
with [`InventoryUIController`](Controller-InventoryUIController) /
[`MonetizationController`](Controller-MonetizationController) for feedback.

## In-world prompts

For every `EggRoot` in the player’s current world (resolved on
`WorldService.WorldChanged`), the controller creates a `ProximityPrompt` and
wires `Triggered → ShowEggShop(eggName)`. Connections are tracked in
`PromptConnections[eggName]` and torn down on world change.

## Egg shop UI

`PlayerGui.NewUI.Frames.EggShop`:

* `PetGrid` — populated by cloning the silhouette pets returned by
  [`Silhouette`](../src/ReplicatedStorage/Modules/Silhouette.luau) for the
  current egg. Already-hatched pets are revealed; others appear as
  silhouettes.
* `SingleHatch`, `MultiHatch`, `AutoHatch` — buttons.
* `Gamepass1Buy`, `Gamepass2Buy` — wired to `MarketplaceService:PromptGamePassPurchase`.

## Auto-hatch

`AutoHatchActive[eggName]` is a flag set by the auto-hatch toggle. While true,
the controller dispatches a hatch every `N` seconds (with a debounce) until
the player either toggles it off, runs out of currency, or reaches the
inventory cap.

## Animation

On `EggService.PlayHatchAnimation`, control is handed to
[`Client_EggController`](../src/StarterPlayer/StarterPlayerScripts/Client_EggController.client.luau)
which renders the cinematic flash / sunburst over the `EggHatchScreen` GUI.
