# Service — PotionsService

**File:** [`src/ServerScriptService/Services/PotionsService.luau`](../src/ServerScriptService/Services/PotionsService.luau)

Manages **potion inventory** and the **timed effects** they activate.

## Two storage buckets

* `Inventory.Potions` — array of `{ PotionKey, Quantity }`. These are the
  collectibles the player can stack.
* `Inventory.ConsumedPotions` — runtime state mirrored into
  `ActivePotions[player][key] = { Name, UsedAt, Expiry }`. `Expiry == 0`
  means infinite duration.

## Potion definitions (built-in)

| Key | Effect |
| --- | --- |
| `SuperLuck` | 15 min, swaps egg roll table to use `LuckProbability` |
| `FuelBoost` | 10 min, ×1.5 fuel |
| `PointsOverload` | 10 min, ×3 distance multiplier on track runs |
| `MagnetPulse` | … (extends pickup radius) |

Definitions are stored in `PotionDefinitions` inside the service so adding a
new potion is a one-table edit.

## Public API

| Method | Purpose |
| --- | --- |
| `HasPotionEffect(player, name)` | Used by `EggService` (probability) and `TrackService` (multipliers). |
| `GetPotionInventory(player)` | Returns the inventory array. |
| `AddPotionToInventory(player, name, quantity)` | Used by rewards / dev-product handlers. |
| `ConsumePotion(player, name)` | Decrement inventory by 1, write `ConsumedPotions[name]`, schedule expiry, recalc multipliers. |
| `Potions` table | Mirror of `PotionDefinitions` exposed for UIs. |

## Client signals

* `HasActivePotion`, `GetRemainingTime` — used by the
  [`PotionsController`](Controller-PotionsController) cache.

## Related

* [Service-EggService](Service-EggService) — uses `SuperLuck`.
* [Service-TrackService](Service-TrackService) — uses `PointsOverload`,
  `FuelBoost`.
* [Service-StarService](Service-StarService) — uses `MagnetPulse`.
