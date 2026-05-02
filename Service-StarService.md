# Service — StarService

**File:** [`src/ServerScriptService/Services/StarService.luau`](../src/ServerScriptService/Services/StarService.luau)

Spawns, tracks, and validates collection of **stars** — the primary
fuel-generation pickup. Also brokers the **Gem** drops that occasionally
substitute for stars.

## Stars and Fuel

`Stars` is the raw count saved on the profile.
`Fuel` is the playable currency consumed by track runs:

```
Fuel = Stars × ( petBonus + rebirthBonus + otherBonus  if any > 0 else 1 )
```

Recalculation happens via `RecalculateFuelForPlayer` whenever any multiplier
changes (pet equip/unequip, rebirth, gamepass purchase).

## Per-player loops

* `UniversalTracker[userId]` — array of currently-spawned star ids (capped per
  `Stats.MaxConcurrentStars`).
* `VIPTracker[userId]` — same, for stars spawned inside the VIP gamepass zone.
* `StarSpawnLoops[userId]` / `VIPSpawnLoops[userId]` — task threads that
  re-spawn stars on a cadence defined in `Stats`.

`Start(player)` is called from [`main`](Bootstrap-main) after data is ready.
`Stop(player)` is called on `PlayerRemoving`.

## Client signals

| Signal | Purpose |
| --- | --- |
| `SpawnStars` | Bulk spawn (initial population) |
| `SpawnStar` | Continuous trickle-spawn |
| `RemoveStar` / `RemoveAllStars` | De-spawn replication |
| `StarCollected` | Position + amount, drives the `EffectsController` billboard popup |
| `GemCollected` | Same for gems |

## Validation

Client requests collection by `starId`. Server checks the id is still tracked
for **that player** and credits the right currency. If the player owns
`DoubleStars`, the credited amount is doubled (`MonetizationService:GetStarsMultiplier`).

## Related

* [Controller-StarController](Controller-StarController) — renders stars and
  runs proximity checks.
* [Controller-PetController](Controller-PetController) — pets locally pick up
  stars by forwarding the same collection request.
