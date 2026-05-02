# Controller — LeaderboardController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/LeaderboardController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/LeaderboardController.luau)

Renders the **per-world leaderboard SurfaceGuis** by cloning a template GUI
onto the `Cash`, `Distance`, and `Rebirth` parts inside each world’s
`Leaderboards_Zone` folder.

## Mapping

```
LeaderboardConfig = {
  Cash      = { FetchMethod = "GetTopCash",        Title = "Top Cash" },
  Distance  = { FetchMethod = "GetTopMaxDistance", Title = "Top Distance" },
  Rebirth   = { FetchMethod = "GetTopRebirths",    Title = "Top Rebirths" },
}
```

## Render flow

1. On `DataReady` and on every `WorldService.WorldChanged`:
2. Find `Workspace.<currentWorld>.Leaderboards_Zone` and its three parts.
3. Destroy any existing children (clean re-render).
4. Clone `PlayerGui.LeaderboardUI` SurfaceGui onto each part.
5. Call the corresponding [`LeaderboardService`](Service-LeaderboardService)
   fetch method.
6. Populate the SurfaceGui’s `ScrollingFrame` by cloning its `Template`
   `Frame` for every entry.
