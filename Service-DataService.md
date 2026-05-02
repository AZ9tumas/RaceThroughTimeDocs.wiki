# Service — DataService

**File:** [`src/ServerScriptService/Services/DataService.luau`](../src/ServerScriptService/Services/DataService.luau)

The single source of truth for **player persistent data**. Wraps
[`ProfileStore`](../src/ServerScriptService/Modules/ProfileStore.luau) with
session-locking, leaderstat replication, and a Promise-based readiness API.

## Data template

```lua
{
  Currencies = { Cash, Gems },
  Stats      = { Points, Rebirths, Fuel, Stars, LauncherLevel, MaxDistanceTraveled },
  Progression = { CurrentWorld, UnlockedWorlds = { … } },
  Inventory   = { PetInventory, EquippedPets, ConsumedPotions, Potions, HatchedEggs },
  Meta        = { RedeemedCodes, UpdateVersion, Settings = { Music, SFX, HidePets, TradingEnabled } },
  DailyReward = { Day, LastClaim, ClaimedDays },
  SeasonPass  = { Season_Tokens, Season_XP, Current_Tier, HasPremiumPass, Claimed_Free_Tiers, Claimed_Premium_Tiers },
}
```

The `ProfileStore` key is `RaceThroughTime_v1`. Bumping it (commented `_v1.1`)
is how we wipe persistent data between deploys.

## Public API (server)

| Method | Purpose |
| --- | --- |
| `Get(player, key)` | Return the live sub-table from `Profile.Data[key]`. **Read-only**, never mutate the result directly. |
| `Update(player, key, mutator)` | Pass `Profile.Data[key]` into `mutator(value) -> value` and replace it. The only sanctioned write path. |
| `GetProfile(player)` | Returns the raw `Profile`. Used by `SeasonPassService` for atomic multi-key updates. |
| `OnSessionReady(player) -> Promise` | Resolves once profile is loaded **and** post-load reconciliation has run. Used by [`main`](Bootstrap-main). |
| `OnDataReady(player) -> Promise` | Resolves once it is safe to read data (older API; prefer `OnSessionReady`). |
| `FireDataReady(player)` | Pushes the latest `Profile.Data` snapshot to the client via the `DataReady` signal. Call this after a multi-step mutation to refresh UI. |

## Client signal

* `DataReady : Knit.Signal` — fires `(player, dataSnapshot)` after every full
  save/sync. All UI controllers listen to this and re-render.

## Side effects

* Creates `leaderstats` (`Cash`, `Gems`) on each player.
* Calls `LeaderboardService:OnPlayerProfileLoaded` and
  `SeasonPassService` reconciliation hooks during `TryResolveSession`.
* Auto-saves on disconnect via ProfileStore’s session locking.

## Common pitfalls

* **Never** keep a reference to the result of `Get` across `Update` calls — the
  table is reassigned inside `Update`.
* **Always** return a value from the mutator passed to `Update`; returning
  `nil` blanks the key.
* `Stars` and `Fuel` are **not** the same currency. `Stars` is the raw
  collected count; `Fuel` is `Stars × Σ(multipliers)`. Recalculating fuel is
  the responsibility of `StarService`.
