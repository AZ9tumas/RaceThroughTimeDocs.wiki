# Controller — InventoryUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/InventoryUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/InventoryUIController.luau)

Binds `PlayerGui.NewUI.Frames.Inventory`. The single most complex UI
controller — manages a 4-column pet grid with selection, equip, lock, delete,
merge, and an "Equip Best" automation button.

## Layout (abbreviated)

```
Inventory
├── Top
│   ├── Main                         -- title bar
│   ├── Close
│   ├── PetsEquipped.Main.Title      -- "Equipped: x/y"
│   ├── PetsEquipped.Main.+          -- prompts ExtraPets gamepass
│   ├── InventorySpace.Main.Title    -- "Inventory: x/y"
│   └── InventorySpace.Main.+        -- prompts ExtraSlots gamepass
├── PetGrid.ScrollingFrame
│   ├── UIGridLayout
│   └── PetTemplate (cloned per pet)
│       ├── UIStroke                  -- color = state
│       ├── Icon, BrainrotName, Multiplier
└── RightPanel
    ├── Main (selected pet display)
    ├── Boost   ("x1.5")
    ├── Equip / Unequip
    ├── Delete
    ├── EquipBest
    ├── Unlock / Lock
    └── Merge
```

## State-driven UIStroke colour

Priority order on the pet template (highest first):

1. **Selected** — `(242, 255, 254)` (white-blue)
2. **Equipped** — `(75, 175, 255)`
3. **Locked**   — `(37, 255, 76)` (green)
4. **Normal**   — `(5, 16, 43)`

The colour itself is the source of truth — there is no separate state cache.

## Operations

| Button | Service call |
| --- | --- |
| Equip / Unequip | `PetService:EquipPet` / `UnequipPet` |
| Delete | `PetService:DeletePet` |
| Lock / Unlock | `PetService:LockPet` |
| Merge | Opens [`PetModalUIController`](Controller-PetModalUIController) merge view |
| EquipBest | Local helper computes top-3 multipliers ignoring locked pets, then `EquipPet` for each |

## Refresh triggers

* `DataReady`
* `PetService.PetEquipped` / `PetUnequipped`
* `InitUI.UpdatePetsInventory()` for legacy paths.
