# Controller — WorldUnlockedUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/WorldUnlockedUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/WorldUnlockedUIController.luau)

Plays the **"World Unlocked!" celebration** (`PlayerGui.WorldUnlockGui`)
when [`WorldService.WorldUnlocked`](Service-WorldService) fires.

## Flow

1. Fade in a dark overlay (`Overlay`).
2. Drop in the `Container` with the `LockIcon`, then `WorldIcon`.
3. Animate the `Title` text. Each step is driven by a `ripple` motion record
   created via `createMotionRecord` (size + transparency, optionally
   rotation), grouped under a [`Trove`](../src/ReplicatedStorage/Shared/Classes/Trove.luau)
   so a mid-animation player leave cleans everything.
4. Hold ~2 s, fade out.

The world icon shown is selected via `Stats.GetWorldIcon(worldName)`.
