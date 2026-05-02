# Controller — IndexUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/IndexUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/IndexUIController.luau)

Renders the **Pet Index** panel — a Pokédex-style view of every pet in the
game, marking which the player has hatched.

## Data source

Entries come from `Stats.Pets` (the master pet table). For each pet it picks
either `UnlockedTemplate` (player owns at least one) or `LockedTemplate`
(silhouette) and clones into `BodyMain.Holder.Scroll`. Clones are cached in
`ReplicatedStorage.Cache` so refreshes don’t reallocate templates.

## Filters

`ActiveFilter` is a numeric world index (0 = all). The buttons row toggles a
filter and re-runs the populate routine. The currently active button is
highlighted via `_activeFilterBtn` so only one is selected at a time.

## Refresh triggers

* `DataReady` — re-renders so newly hatched pets become unlocked.
* `WorldService.WorldChanged` — implicit re-render via the bound data.
