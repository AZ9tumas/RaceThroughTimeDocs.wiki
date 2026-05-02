# Service — EggService

**File:** [`src/ServerScriptService/Services/EggService.luau`](../src/ServerScriptService/Services/EggService.luau)

Handles **egg purchasing and instant hatching**. There are no egg objects in
the inventory — purchasing an egg immediately rolls a pet, adds it to
`Inventory.PetInventory`, and triggers the hatch animation client-side.

## Client signals

| Signal | Payload | Used for |
| --- | --- | --- |
| `PetObtained` | `(petInfo)` | Notify the obtaining client of the new pet |
| `PlayHatchAnimation` | `(eggType, petType, rarity, …)` | Triggers `EggController` hatch animation |
| `HatchedEggsUpdated` | `(eggType)` | First-time hatch unlock — used to gate egg progression |

## Key methods

* `EggService:HatchEgg(player, eggType)` — internal helper. Validates egg
  config, **prerequisite egg** progression (`Stats.CanHatchEgg`), inventory
  capacity (with `ExtraSlots` gamepass bonus), then rolls a pet using
  `Stats.CalculateStackedProbability` to combine base / `Luck` / `SuperLuck`
  probability tables.
* `EggService.Client:PurchaseEgg(player, eggType, count)` — exposed remote.
  Charges currency through `DataService:Update`, calls `HatchEgg`, on success
  appends the pet to inventory.

## Probability stacking

Each pet entry on an egg can declare three probabilities:

```
Probability       -- baseline
LuckProbability   -- used when player has Luck gamepass OR LuckParty bonus
SuperLuckProbability -- used when player has SuperLuck gamepass OR potion
```

`Stats.CalculateStackedProbability` blends them so that the rarer the pet, the
larger the multiplicative bump from each modifier. This means buffs are
**additive** in source but the effective rate is computed in one place — the
`Stats` module — to keep the math auditable.

## Persistence

* On successful hatch, `Inventory.PetInventory` is appended.
* `Inventory.HatchedEggs[eggType] = true` records first-time hatches and is
  used to gate buying the next-tier egg in the same world.

## Related

* [Service-PetService](Service-PetService) — handles equipping/spawning the
  resulting pet.
* [Controller-EggController](Controller-EggController) — drives the
  `EggShop` UI and prompts purchases.
* [Controller-MonetizationController](Controller-MonetizationController) —
  reads ownership flags consumed here.
