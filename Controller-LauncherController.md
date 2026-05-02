# Controller — LauncherController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/LauncherController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/LauncherController.luau)

Renders the **3D launcher BillboardGui** that floats over each world’s
`LauncherZone`. Mirrors [`LauncherService`](Service-LauncherService) state.

## Displayed values

* `CurrentLevelLabel` — `"Lv N"`
* `CurrentMultiplierLabel` — `"×M"` from `1.1 * 1.523 ^ (N-1)`
* `TargetMultiplierLabel` — same formula at `N+1`
* `PercentageLabel` + `ProgressFrame` — fraction of
  `MaxDistanceTraveled / GetUpgradeRequirement(N+1)`
* `ProgressLabel` — formatted current/target distance.

`BASE_MULTIPLIER` and `MULTIPLIER_GROWTH_RATE` are mirrored as constants here
to avoid a remote round-trip on every refresh.

## Refresh triggers

* `DataReady` — pulls a new `MaxDistanceTraveled`, `LauncherLevel`.
* `LauncherService.LauncherUpgraded` — hard refresh + sound effect.
* `WorldService.WorldChanged` — re-resolves UI references for the new
  world’s `LauncherZone`.
