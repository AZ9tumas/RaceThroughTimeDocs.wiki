# Service — SprintService

**File:** [`src/ServerScriptService/Services/SprintService.luau`](../src/ServerScriptService/Services/SprintService.luau)

Server-authoritative **sprint** mechanic — replaces an older
`DoubleJumpController` design.

## Behaviour

* Holding **Left Shift** on the client triggers
  `SprintService.Client:SetSprinting(true)`.
* Server validates the humanoid is alive, then sets
  `humanoid.WalkSpeed = Stats.SprintWalkSpeed`.
* On release / character respawn / player removing, `WalkSpeed` reverts to
  `Stats.NormalWalkSpeed`.

`SprintingPlayers[userId]` is the in-memory boolean. There is no persisted
state — sprint always starts disabled.

## Why server-side

WalkSpeed is replicated in only one direction (server → client), so trusting
the client to set it would be a trivial speed-hack vector. The server checks
the request and is the only writer.

## Related

* [Controller-SprintController](Controller-SprintController) — input handling.
* [Controller-TrackController](Controller-TrackController) — disables sprint
  while on the track via `IsPlayerOnTrack` check.
