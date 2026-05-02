# Service — LapService

**File:** [`src/ServerScriptService/Services/LapService.luau`](../src/ServerScriptService/Services/LapService.luau)

Tracks **lap progress** for ongoing track runs and exposes it via
`ReplicatedStorage.PlayerLaps` so any client can render it without a
per-frame remote round-trip.

## Replication trick

For each tracked player, the service maintains a `NumberValue` named after
the player’s `UserId` under `ReplicatedStorage.PlayerLaps`. Its `Value` is
the lap percentage `[0, 1]`. Two attributes carry the contextual world names:

```
NumberValue.Value           = lap percentage (0..1)
NumberValue:GetAttribute("LaunchWorldName")
NumberValue:GetAttribute("TargetWorldName")
```

Clients (e.g. the global progress bar in
[`TrackController`](Controller-TrackController)) just read these values; no
remote events are needed.

## API

* `StartTracking(player, params)` — called by `TrackService` on `RequestStartRun`.
  Stores kinematic params (`startTime`, `startAngle`, `initialSpeed`,
  `acceleration`, `maxSpeed`, `worldRadius`) in `TrackedPlayers`.
* `StopTracking(player)` — called on `RequestEndRun`.
* `GetLapInfo(player) -> LapInfo` (also exposed to clients via Knit).

A single `RunService.Heartbeat` connection samples every tracked player’s
elapsed time and updates the `NumberValue`.

## Related

* [Service-TrackService](Service-TrackService) — caller.
* [Controller-TrackController](Controller-TrackController) — reader.
