# Controller — SprintController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/SprintController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/SprintController.luau)

Input handler for **Left Shift sprinting**. Replaces the older
`DoubleJumpController`.

## Behaviour

* `UserInputService.InputBegan / InputEnded` on `Enum.KeyCode.LeftShift` calls
  `SprintService.Client:SetSprinting(state)`.
* While `IsPlayerOnTrack()` is true (queried from
  [`TrackController`](Controller-TrackController)), sprint requests are
  ignored so the player can’t accelerate the track kinematics.
* `CharacterAdded` resets `isSprinting` to `false` so respawning never leaves
  the character stuck in sprint state.

The actual `WalkSpeed` write happens server-side — see
[`SprintService`](Service-SprintService).
