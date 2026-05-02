# Controller — UIFramesController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/UIFramesController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/UIFramesController.luau)

Centralises **opening, closing, and animating all top-level frames** so each
specialised UI controller doesn’t reimplement show/hide.

## Registered frames

```
type FrameName =
  "Shop" | "Inventory" | "PetModal" | "Merge" | "Settings" |
  "DailyRewards" | "Rebirth" | "World" | "TradePlayerList" |
  "TradeMain" | "Gameplay" | "ServerBonus" | "FinalDistance" |
  "Index" | "EggShop"
```

Each entry is a `FrameEntry`:

```
{
  Frame: Frame,
  ScreenGui: ScreenGui?,
  AnimationType: "None" | "SlideBottom" | "SlideLeft",
  OriginalPosition: UDim2?,
}
```

`OriginalPosition` is captured once at register time so the slide animation
can `TweenService` back to the same origin without drift.

## API

| Method | Purpose |
| --- | --- |
| `Register(name, frame, animationType?)` | Called by each specialised controller during `KnitInit`. |
| `Open(name)` / `Close(name)` | Run the animation, manage mutual exclusion (e.g. opening Inventory closes PetModal). |
| `Toggle(name)` | Convenience. |
| `IsOpen(name) -> bool` |  |

## Why centralise

* Mutual-exclusion rules (e.g. you cannot have both Trade and Inventory open
  during a track run) live in one place.
* The slide-animation timing is consistent across every panel.
