# Controller — RewardGainedUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/RewardGainedUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/RewardGainedUIController.luau)

Renders the **post-track-run reward popup** (`PlayerGui.RewardGained`) — the
big "you earned X cash and Y points" celebration after `TrackEnded` fires.

## Templates

* `PointsTemplate` and `CashTemplate` are detached from the container at init
  so the live container is empty. New entries clone the relevant template
  on demand.

## Animation

Each entry uses two `ripple` motions (`size` driving a `UIScale`,
`transparency` driving label transparency) so entries pop in, hold, and fade
out. The number itself is formatted via `formatLargeNumberThousands` (e.g.
`1,200,000`).

## Trigger

Listens to `TrackService.TrackEnded` (and any other "reward gained" signal)
to know what to render.
