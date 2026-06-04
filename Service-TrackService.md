# Service — TrackService

**File:** [`src/ServerScriptService/Services/TrackService.luau`](../src/ServerScriptService/Services/TrackService.luau)

Validates and rewards **track runs**. A run is the core gameplay loop: the
player consumes their `Fuel` and is launched along a circular arena track,
travelling a distance proportional to fuel × multipliers. All movement,
camera, and VFX are driven **client-side** by
[`TrackController`](Controller-TrackController); the server only validates
input, awards cash/records, runs lap tracking, and handles world-unlock checks.

## Run lifecycle

1. **Client** calls `TrackService.Client:RequestTrackStart()`.
2. Server validates: rate-limit debounce (1 s), player not already on track,
   character present, minimum 25 fuel, player within `GateProximityDistance`
   of a gate.
3. Server computes `trackY` (average gate Y + character height offset),
   `initialAngle`, `worldRadius`, and two independent motion curves via
   `Stats.BuildTrackCurves`:
   * **Theoretical curve** — `initialSpeed`, `acceleration`, `maxSpeed`,
     `postRampAcceleration` — drives the client distance counter.
   * **Physical curve** — `physicalInitialSpeed`, `physicalAcceleration`,
     `physicalMaxSpeed`, `physicalPostRampAcceleration` — drives the body
     mover (same shape every run; fuel/multipliers scale distance, not
     physical speed).
4. Server **teleports the original character** to the arena centre
   (`center.X, trackY, center.Z`) so it stays out of view. The client
   anchors it and hides it after creating the `TrackChar` clone.
5. Server fires `TrackStarted` to the client with the full param table.
   Stores all params in `PlayersOnTrack[userId]` and forwards them to
   [`LapService`](Service-LapService) (using the **physical** curve).
6. **Client** owns all motion (see [`Controller-TrackController`](Controller-TrackController)).
7. **Client** calls `RequestTrackEnd(distanceTraveled, worldUnlocked)` when the
   run's `totalTime` elapses. Server clamps client distance to `totalDistance`,
   applies rewards, updates `MaxDistanceTraveled`, fires `TrackEnded`.
8. Optionally fires `EarlyWorldUnlock` when the player's distance passes the
   next-world threshold mid-run (checked every `0.5 s` via server heartbeat).

## Rate limiting

`PlayerRequestDebounce[userId]` enforces a **1 s** cooldown between any
`Request*` calls — prevents spam of both start and end requests.

## Reward computation

* Distance → **Cash** via `Stats.WorldCashRates` (per 1,000 distance units),
  then multiplied by rebirth cash multiplier (`RebirthStats`).
* `MaxDistanceTraveled` is updated if the run beats the player's all-time best.
* World unlock uses the **highest unlocked world** (not current world) as the
  baseline — `GetNextWorldToUnlock` walks `Stats.WorldOrder`.
* Hitting the next-world threshold (with matching rebirth requirement)
  triggers `WorldService:GiveWorldToPlayer` + a black-screen teleport.

## Cancellation

`CancelTrackRun(player)` — no rewards; cleans up the run, teleports player
back to the spawn of their current world, fires `TrackEnded` with
`cancelled = true`.

## VFX delegation

Trail and aura cleanup (server-side emitters on the original character) is
delegated to [`TrackVFXService:CleanupAllVFX`](Service-TrackVFXService) inside
`CleanupTrackRun`. All in-run VFX are client-side.

## Tutorial integration

`notifyTutorial` is a **decoupled guarded call** (wrapped in `pcall`). It is
a safe no-op if `TutorialService` is absent. Called with:

* `OnRunStarted(player)` — when `RequestTrackStart` succeeds.
* `OnRunEnded(player)` — on normal end, early world unlock, and end from
  `EndTrackRun`.

## Client signals

| Signal | Direction | Payload |
| --- | --- | --- |
| `TrackStarted` | Server → Client | Full param table (theoretical + physical curves, trackY, center, etc.) |
| `TrackEnded` | Server → Client | `{ distanceTraveled, cashEarned, percentageToNextWorld, unlockRequirement, rebirthRequirement, cancelled? }` |
| `Overdrive` | Server → Client | One-shot speed-boost effect |
| `EarlyWorldUnlock` | Server → Client | `{ distanceTraveled, cashEarned, newWorld }` |

## Related

* [Service-LapService](Service-LapService) — receives physical-curve params to
  mirror run progress into `ReplicatedStorage.PlayerLaps`.
* [Service-LauncherService](Service-LauncherService) — launcher multiplier
  feeds into `totalDistance`.
* [Service-TrackVFXService](Service-TrackVFXService) — `CleanupAllVFX` called
  on every run exit path.
* [Service-TutorialService](Service-TutorialService) — notified on run
  start/end via guarded hook.
