# Service — EnchantmentService

**File:** [`src/ServerScriptService/Services/EnchantmentService.luau`](../src/ServerScriptService/Services/EnchantmentService.luau)

Lets players spend **Gems** to enchant pets with three pet-scoped bonuses:
**Speed**, **MoreGems**, and **MoreStars**. Each player gets a personal,
randomised set of *offers* per enchantable world on join; applying an offer
consumes it.

## Where it lives in the profile

Enchantments are stored directly on the pet inside
`Profile.Data.Inventory.PetInventory[i]`:

```lua
petData.Enchantments = {
  Speed     = 12,  -- +12% velocity
  MoreGems  = 7,   -- +7% gems on collect
  MoreStars = 5,   -- +5% star equivalents on collect
}
```

ProfileStore persists this automatically — no template change is required.
**Legacy pets** (created before the system existed) simply have no
`Enchantments` field, and the helpers below return `0` / `1.0` for them, so
nothing breaks.

## Config — `EnchantmentStats`

[`ReplicatedStorage.Modules.Stats.EnchantmentStats`](../src/ReplicatedStorage/Modules/Stats/EnchantmentStats.luau)
declares every enchantment type and per-world offer pool:

```lua
EnchantmentStats.Types = {
  Speed     = { Equation = "50 * x + 20 * y + 100 * z", DisplayName = …, Description = … },
  MoreGems  = { Equation = "75 * x + 30 * y + 150 * z", … },
  MoreStars = { Equation = "75 * x + 30 * y + 150 * z", … },
}

EnchantmentStats.WorldConfigs = {
  TheRomanEmpire = { OfferCount = 3, PercentageRanges = { Speed = {5,15},  MoreGems = {5,15},  MoreStars = {5,15}  } },
  TheVikingAge   = { OfferCount = 4, PercentageRanges = { Speed = {10,25}, MoreGems = {10,25}, MoreStars = {10,25} } },
  MedievalTimes  = { OfferCount = 5, PercentageRanges = { Speed = {20,40}, MoreGems = {20,40}, MoreStars = {20,40} } },
  ThePirateEra   = { OfferCount = 6, PercentageRanges = { Speed = {35,60}, MoreGems = {35,60}, MoreStars = {35,60} } },
}
```

The `Equation` string is evaluated server-side via `loadstring` (so the place
must have `ServerScriptService.LoadStringEnabled = true`). Compiled chunks
are cached. Variables:

| Var | Meaning |
| --- | --- |
| `x` | `petData.TierLevel` of the pet being enchanted |
| `y` | the rolled `Percentage` of the offer |
| `z` | world index along [`WorldStats.WorldOrder`](../src/ReplicatedStorage/Modules/Stats/WorldStats.luau) (1..6) |

`MinWorldIndex = 3` gates the feature: worlds 1–2 (`JurassicPeriod`,
`AncientEgypt`) never produce offers.

## Offer lifecycle

```
PlayerAdded ─► DataService:OnDataReady ─► GenerateOffersForPlayer
                                              │
                                              ▼
                       PlayerOffers[userId][worldName] = {
                         Offers = { { ID, Type, Percentage }, ... },
                         NextID,
                       }

Client:GetOffers(worldName) ─► returns shallow clone
Client:EnchantPet(petID, world, enchID)
                  │
                  ▼
        validate world, pet, offer
                  │
                  ▼     duplicate-type check
                  ▼     cost = EvaluateEquation(Equation, tier, %, worldIdx)
                  ▼     gems check
                  ▼
        deduct Gems → write petData.Enchantments[Type] = %
                  │
                  ▼
        table.remove(offers, i)  -- consume
                  │
                  ▼
        FireDataReady + OffersUpdated signal
```

Offers are **session-only** — they are regenerated next time the player joins.

## Public methods

| Method | Purpose |
| --- | --- |
| `GetOffers(player, worldName) -> { Offer }?` | Read-only clone of the offer list for a world. |
| `ComputeOfferCost(player, world, enchID, petTier) -> (number?, reason?)` | Pre-flight cost computation for UI. |
| `EnchantPet(player, petID, worldName, enchID) -> (success, info or reason)` | The main mutation. |
| `GetPetEnchantmentPercentage(petData, type) -> number` | Helper for other services. Returns `0` if pet has no enchantment of that type. |
| `GetEquippedPetsMultiplier(player, type) -> number` | Sum of enchantment % across **equipped** pets, expressed as a multiplier (`1 + Σ% / 100`). Returns `1.0` if no equipped pet carries the type. |

## Client API

| Method | Returns |
| --- | --- |
| `Server:GetOffers(worldName)` | `Promise<{ Offer }?>` |
| `Server:EnchantPet(petID, world, enchID)` | `Promise<(success, info)>` |

## Client signal

* `OffersUpdated : Knit.Signal` — `(worldName, offers)` fires after an offer
  is consumed so any open enchantment UI can refresh.

## Runtime application of bonuses

The bonuses are **read** by other services through the two helpers above:

| Bonus | Read by | Site |
| --- | --- | --- |
| `Speed` | [`PetService`](Service-PetService) | `SpawnPetModel` and `EquipPet` apply `velocity *= 1 + Speed%/100` **after** the `MaxPetSpeed` cap (cap bypass is by design). |
| `MoreGems` | [`StarService`](Service-StarService) | `Client:CollectStar` Gems branch multiplies `finalGemValue` by `GetEquippedPetsMultiplier(player, "MoreGems")`. |
| `MoreStars` | [`StarService`](Service-StarService) | Both `CollectStarServer` (pet-collected) and the regular branch of `Client:CollectStar` (player-collected) multiply `starEquivalent` by `GetEquippedPetsMultiplier(player, "MoreStars")`. |

Because every call goes through `GetPetEnchantmentPercentage` /
`GetEquippedPetsMultiplier`, legacy pets without `Enchantments` resolve to a
no-op multiplier of `1.0`.

## Stacking rules

* A single pet may carry **at most one of each enchantment type** — attempting
  to apply a second of the same type returns `(false, "Pet already has this enchantment type")`.
* Multiple equipped pets stack **additively** for player-collection bonuses:
  two pets with `+10%` MoreGems give `1.20×` gems.

## Related

* [Controller-EnchantmentController](Controller-EnchantmentController) — thin
  client wrapper that exposes `GetOffers` and `EnchantPet`.
* [Service-PetService](Service-PetService) — consumes the Speed bonus.
* [Service-StarService](Service-StarService) — consumes MoreGems / MoreStars.
* [Service-DataService](Service-DataService) — persists `petData.Enchantments`.
