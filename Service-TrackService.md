# Service — TrackService

**File:** [`src/ServerScriptService/Services/TrackService.luau`](../src/ServerScriptService/Services/TrackService.luau)

Validates and rewards **track runs**. A run is the core gameplay loop: the
player consumes their `Fuel` and is launched along a circular arena track,
travelling a distance proportional to fuel × multipliers.

## Run lifecycle

1. **Client** calls `TrackService.Client:RequestStartRun()`.
2. Server picks the closest `Track_Gates.Gate_N` to the player, computes
   `startAngle`, `worldRadius`, and the kinematic params (`initialSpeed`,
   `acceleration`, `maxSpeed`, `totalTime`, `totalDistance`) from `Stats` and
   `Fuel`.
3. Fires `TrackStarted` to the client. Stores all params in
   `PlayersOnTrack[userId]` and forwards them to [`LapService`](Service-LapService).
4. **Client** owns motion (see [`Controller-TrackController`](Controller-TrackController)).
5. **Client** calls `RequestEndRun()`. Server verifies state, applies rewards,
   updates `MaxDistanceTraveled`, fires `TrackEnded`.
6. Optionally fires `EarlyWorldUnlock` when the run **passes through** the
   distance threshold of the next world (checked at most every `0.5 s`).

## Rate limiting

Each player has a `1 s` debounce (`PlayerRequestDebounce`) on
`Request*` calls — anti-spam for both starting and ending runs.

## Reward computation

* Distance generates **Cash** via `Stats.CalculateCashReward`, with multipliers
  from rebirth (`RebirthStats`), gamepasses (`MonetizationService`), potions
  (`PotionsService`), and `ServerBonusService` parties.
* Hitting a new world threshold triggers `WorldService:GiveWorldToPlayer` and
  fires `Overdrive` for the visual boom on the client.

## VFX delegation

Trail and aura are delegated to [`TrackVFXService`](Service-TrackVFXService),
which is told to apply / remove on `TrackStarted` / `TrackEnded`.

## Client signals

| Signal | Purpose |
| --- | --- |
| `TrackStarted` | `(params)` — drives client kinematics |
| `TrackEnded` | `(rewards)` — closes UI, applies fade-out |
| `Overdrive` | One-shot effect when crossing a multiplier threshold |
| `EarlyWorldUnlock` | World name unlocked mid-run |

## Related

* [Service-LapService](Service-LapService) — mirrors the run progress into
  `ReplicatedStorage.PlayerLaps` so spectators / mini-maps can render it.
* [Service-LauncherService](Service-LauncherService) — `LauncherLevel`
  multiplier feeds into `totalDistance`.
