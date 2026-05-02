# Service — LauncherService

**File:** [`src/ServerScriptService/Services/LauncherService.luau`](../src/ServerScriptService/Services/LauncherService.luau)

Owns the **launcher upgrade** system that scales the fuel-to-distance
multiplier on every track run.

## Formulas

```
Multiplier(level)        = 1.1 * 1.523 ^ (level - 1)         -- level 1 returns 1
UpgradeRequirement(L)    = 1000 * 1.6 ^ ((L - 2) ^ 2)        -- only valid for L > 1
```

Players upgrade by reaching the required `MaxDistanceTraveled` and consuming
the upgrade button. The level is stored in `Profile.Data.Stats.LauncherLevel`.

## Public methods

* `GetMultiplier(level)` / `GetUpgradeRequirement(level)` — pure helpers.
* `CanPlayerUpgrade(player) -> (bool, nextLevel?, requirement?)`
* `Client:RequestUpgrade(player)` — runs validation and bumps
  `Stats.LauncherLevel`. Fires `LauncherUpgraded`.
* `Client:GetState(player)` — used by
  [`LauncherController`](Controller-LauncherController) to render the
  3D BillboardGui.

## Client signals

* `LauncherUpgraded` — close UI, refresh distance preview.
* `UpdateLauncherClient` — partial state update without a full data refresh.

## Related

* [Service-TrackService](Service-TrackService) — multiplies `totalDistance`
  by `GetMultiplier`.
