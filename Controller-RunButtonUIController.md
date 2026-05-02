# Controller — RunButtonUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/RunButtonUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/RunButtonUIController.luau)

Renders the **"Run!" button** (`PlayerGui.NewUI.Gameplay.Run.Run`).

Visibility is computed on every relevant event by `UpdateVisibility()`:

```
if TrackController:IsOnTrack()       then  hide
elseif UIController:IsRequestingTrack() then  hide
else  visible iff UIController:IsPlayerNearGate()
```

So the button only appears when the player is standing near a `Track_Gate`
and is not already running / requesting a run.

The click handler simply calls `TrackController:RequestStart()`.
