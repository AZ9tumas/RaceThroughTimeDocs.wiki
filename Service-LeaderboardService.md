# Service — LeaderboardService

**File:** [`src/ServerScriptService/Services/LeaderboardService.luau`](../src/ServerScriptService/Services/LeaderboardService.luau)

Cross-server leaderboards persisted in
[`OrderedDataStore`](https://create.roblox.com/docs/cloud-services/data-stores/ordered-data-stores).

## Stores

| Stat | DataStore |
| --- | --- |
| `Rebirths` | `Leaderboard_Rebirths` |
| `MaxDistance` | `Leaderboard_MaxDistance` |
| `Cash` | `Leaderboard_Cash` |

Top `TOP_N = 10` entries are cached in memory and refreshed every
`REFRESH_INTERVAL = 30 * 60` seconds.

## Sync points

* On `PlayerAdded` and on every `DataReady` push, `SavePlayerToStores(player)`
  writes the player’s **floored, non-negative** values to all three stores.
* The 30-minute refresh thread fetches `Page = OrderedDataStore:GetSortedAsync`
  for each store, then resolves usernames via `Players:GetNameFromUserIdAsync`
  with pcall fallbacks.

## Client API

`Client:GetTopRebirths()`, `GetTopMaxDistance()`, `GetTopCash()` return the
cached arrays. Clients render via
[`LeaderboardController`](Controller-LeaderboardController) on the per-world
`Leaderboards_Zone` parts.

## Failure modes

OrderedDataStore writes are retried only via `pcall` once per call; persistent
errors are logged. The cache is intentionally never cleared — stale data is
preferable to an empty board.
