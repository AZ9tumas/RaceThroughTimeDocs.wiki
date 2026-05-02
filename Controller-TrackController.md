# Controller — TrackController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/TrackController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/TrackController.luau)

Drives the **track-running gameplay** on the client. The server tells it the
kinematic params; this controller moves the character along the arena arc and
updates the live distance / progress UI every frame.

## Run kinematics

Received from `TrackService.TrackStarted`:

* `startAngle`, `worldRadius`, `trackCenter`
* `initialSpeed`, `acceleration`, `maxSpeed`, `totalTime`, `totalDistance`

A `BindToRenderStep` callback computes the current `angle` and projects it
onto the world circle to set `HumanoidRootPart.CFrame`. `BodyMovers` cloned
from `ReplicatedStorage.Assets.BodyMovers` are used for collision-friendly
acceleration on the server side.

## UI surfaces driven

* `PlayerGui.UI_LiveDistance.DistanceCounter` — live "distance travelled".
* `PlayerGui.NewUI.Gameplay.GlobalRunProgress` — multi-player progress
  indicators (one per other player), positions read from
  `ReplicatedStorage.PlayerLaps` (see [`LapService`](Service-LapService)).
* `PlayerGui.NewUI.Gameplay.Progress` — local progress bar fill.
* `PlayerGui.NewUI.ActiveGameplay.Bottom.Skip` — early-end button.

`SafeGetHeadshot(userId)` is wrapped in `pcall`; failures fall back to a
placeholder so a thumbnail outage never errors the run UI.

## Public API

* `IsOnTrack() -> bool` — used by `SprintController`, `PetController`,
  `RunButtonUIController`.
* `RequestStart()` / `RequestEnd()` — wraps the server signals + sets
  `UIController.IsRequestingTrack`.

## Cleanup

`skipButtonConnection` and the BindToRenderStep are torn down on
`TrackEnded` so a player can start consecutive runs without leaks.
