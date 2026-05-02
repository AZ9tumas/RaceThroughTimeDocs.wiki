# Service — WorldService

**File:** [`src/ServerScriptService/Services/WorldService.luau`](../src/ServerScriptService/Services/WorldService.luau)

Owns world unlock state and player teleportation.

## World folders

Each world is a folder directly under `Workspace`, named after its key in
`Stats.WorldOrder` (e.g. `JurassicPeriod`, `StoneAge`). Each contains:

* `SpawnLocation` (the pad the player teleports onto)
* `Track_System.Track_Gates.Gate_0..3` (used by `TrackService`)
* `Leaderboards_Zone.{Cash,Distance,Rebirth}` (used by `LeaderboardController`)
* `LauncherZone` (used by `LauncherController`)

## Public methods

* `GetPlayerCurrentWorld(player) -> string`
* `PlayerHasWorld(player, name) -> bool`
* `TeleportPlayerToWorld(player, name)` — verifies access then sets
  `HumanoidRootPart.CFrame` to the world’s `SpawnLocation`. Fires
  `WorldChanged` and `DataUpdated`.
* `GiveWorldToPlayer(player, name)` — appends to `Progression.UnlockedWorlds`
  and fires `WorldUnlocked`. Called from `TrackService.EarlyWorldUnlock` and
  `RebirthService.Bonus.World`.
* `Client:RequestTeleportToWorld(name)` — exposed to clients via Knit.

## Client signals

| Signal | Purpose |
| --- | --- |
| `WorldChanged` | UI re-syncs world name, leaderboards, eggs |
| `DataUpdated` | Compact snapshot push (used by NewUI components) |
| `WorldUnlocked` | Triggers the [`WorldUnlockedUIController`](Controller-WorldUnlockedUIController) flash |

## Related

* [Controller-WorldUIController](Controller-WorldUIController) — selection UI.
* [Stats.WorldOrder](../src/ReplicatedStorage/Modules/Stats/WorldStats.luau) —
  ordering used by all world-aware UI.
