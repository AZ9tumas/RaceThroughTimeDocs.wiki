# Service — LapService

**File:** [`src/ServerScriptService/Services/LapService.luau`](../src/ServerScriptService/Services/LapService.luau)

Tracks **run progress** for ongoing track runs and exposes it via
`ReplicatedStorage.PlayerLaps` so any client can render it without a
per-frame remote round-trip.

## Replication design

For each tracked player the service maintains a `NumberValue` named after
`player.UserId` under `ReplicatedStorage.PlayerLaps`. Its `Value` is the
**progress percentage** (0–1) toward the next world unlock, calculated
server-side every `Heartbeat`.

```
NumberValue.Value                              = progress percentage (0..1)
NumberValue:GetAttribute("LaunchWorldName")    -- world the run started in
NumberValue:GetAttribute("TargetWorldName")    -- next world to unlock
NumberValue:GetAttribute("PlayerName")         -- display name
```

Clients (e.g. the `GlobalRunProgress` bar in
[`TrackController`](Controller-TrackController)) read these values directly;
no remote events are needed for per-frame updates.

## Lap / progress percentage calculation

`CalculateLapPercentage` uses **closed-form integration** of the physical
speed curve (passed via `TrackingData`) against `unlockRequirement`:

```lua
currDist    = Stats.CalculateDistanceTravelled(data.startTime, data.totalDistance, elapsedTime)
percentage  = (currDist % data.unlockRequirement) / data.unlockRequirement
```

> **Note:** The formula uses `% unlockRequirement` (modulo) so that if a
> player travels past a full unlock cycle within one run the bar wraps back
> to 0 and counts toward the *next* unlock. This is the current approach vs.
> a simple circumference-based fraction — it ties progress directly to the
> world unlock threshold rather than the track circumference.

`TrackingData` uses the **physical** speed curve (same parameters that drive
the body mover) because angular progress around the arena is determined by
physical motion, not theoretical distance.

## API

| Method | Description |
| --- | --- |
| `StartTracking(player, launchWorld, targetWorld, trackData?)` | Creates / replaces the player's `NumberValue`, stores `TrackingData`. Called by `TrackService` at run start. |
| `SetTrackingData(player, trackData)` | Updates `TrackedPlayers` mid-run (e.g. after server re-validates params). |
| `StopTracking(player)` | Clears `TrackedPlayers[userId]`; resets the `NumberValue` to 0 and sets both world attributes to the player’s current world. |
| `CreatePlayerLapValue(player)` | Idempotent — creates the `NumberValue` if absent; called on `PlayerAdded`. |
| `RemovePlayerLapValue(player)` | Destroys the `NumberValue`; called on `PlayerRemoving`. |
| `GetLapInfoForPlayer(player) -> LapInfo?` | Returns `{ LaunchWorldName, TargetWorldName, LapPercentage, Player }`. |
| `LapService.Client:GetLapInfo(_, targetPlayer) -> LapInfo?` | Client-callable wrapper around `GetLapInfoForPlayer`. |

### Types

```luau
export type LapInfo = {
    LaunchWorldName: string,
    TargetWorldName: string,
    LapPercentage:   number,  -- 0..1
    Player:          Player,
}

export type TrackingData = {
    player:               Player,
    launchWorld:          string,
    targetWorld:          string,
    startTime:            number,
    startAngle:           number,
    initialSpeed:         number,   -- physical
    acceleration:         number,   -- physical ramp
    maxSpeed:             number,   -- physical
    rampDuration:         number?,
    postRampAcceleration: number?,  -- physical post-ramp
    worldRadius:          number,
    unlockRequirement:    number?,
    totalDistance:        number,
}
```

## Lifecycle hooks

`KnitInit` creates the `PlayerLaps` folder, seeds all existing players, and
subscribes to `player:GetAttributeChangedSignal("CurrentWorld")` so the
`NumberValue`’s world attributes stay in sync for players who are **not**
actively running.

`KnitStart` connects a single `RunService.Heartbeat` that iterates
`TrackedPlayers` and writes the updated percentage each frame.

## Related

* [Service-TrackService](Service-TrackService) — calls `StartTracking` /
  `StopTracking` at run boundaries.
* [Controller-TrackController](Controller-TrackController) — reads
  `ReplicatedStorage.PlayerLaps` for the `GlobalRunProgress` multi-player bar.
