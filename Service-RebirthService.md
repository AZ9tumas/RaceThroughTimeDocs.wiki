# Service — RebirthService

**File:** [`src/ServerScriptService/Services/RebirthService.luau`](../src/ServerScriptService/Services/RebirthService.luau)

Long-term progression. A **rebirth** spends accumulated `Cash`, resets per-run
state, and grants permanent multipliers + side rewards.

## Effects of a rebirth

| Reset | Kept | Granted |
| --- | --- | --- |
| `Stats.Stars = 0` | All gemstone / cash multipliers from previous rebirths | Bonus `Gems` |
| `Stats.Fuel = Stats.StartingFuel` | `MaxDistanceTraveled` | Bonus `Cash` |
| Cash spent (cost from `RebirthStats`) | Pets (unless `KeepPets = false`) | Free pet (if configured) |
| `Stats.Rebirths = newLevel` |  | World unlock (if configured) |

The full schedule lives in
[`ReplicatedStorage.Modules.RebirthStats`](../src/ReplicatedStorage/Modules/RebirthStats.luau)
— see `RebirthStats.Rebirths[N]` for the cost / reward / `KeepPets` flag.

## Public methods

* `CanPlayerRebirth(player) -> (bool, nextRebirthConfig?)`
* `PerformRebirth(player) -> (success, errorMsg?, resultData?)`
* `GetMultiplierForPlayer(player)` — used by other services for combined
  bonus calculations.

## Client signals

| Signal | Purpose |
| --- | --- |
| `RebirthCompleted` | Drives the rebirth UI flash + transition |
| `RebirthAvailable` | Used to highlight the rebirth button when the player crosses the cost threshold |

## Related

* [Controller-RebirthUIController](Controller-RebirthUIController) — UI panel
  showing requirements and rewards.
* [Service-StarService](Service-StarService) — its multiplier sum changes on
  rebirth, so `RecalculateFuelForPlayer` is called immediately after.
