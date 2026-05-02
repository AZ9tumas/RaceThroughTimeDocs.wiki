# Controller — WorldUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/WorldUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/WorldUIController.luau)

Renders the **world selection** carousel
(`PlayerGui.NewUI.Frames.WorldSelect`).

## UI elements

```
WorldSelect
├── CurrentWorld (ImageLabel)
│   └── Lock     -- shown when world is locked
├── Left, Right  -- adjacent world preview thumbnails
├── LeftArrow, RightArrow (TextButton)
├── WorldName    -- TextLabel with current selection
└── Teleport     -- TextButton
```

## State

* `selectedIndex` walks `Stats.WorldOrder`.
* Locked worlds (not in `Profile.Progression.UnlockedWorlds`) display the
  `Lock` icon; pressing **Teleport** on a locked world is rejected by
  `WorldService:RequestTeleportToWorld`.

## Refresh triggers

* `DataReady` — re-pull unlocked worlds.
* `WorldService.WorldChanged` — sync `selectedIndex` to the current world.
* `WorldService.WorldUnlocked` — enable the lock icon for the new world.

## Convention

Image lookups use `Stats.GetWorldIcon(worldName)` — keep adding new worlds
through `Stats.WorldOrder` rather than introducing parallel lists here.
