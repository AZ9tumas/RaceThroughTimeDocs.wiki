# Controller — EffectsController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/EffectsController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/EffectsController.luau)

Renders the **floating "+N stars / gems" billboard** that appears above the
player when stars or gems are picked up.

## Source

Listens to two server signals from [`StarService`](Service-StarService):

* `StarCollected(position, amount)` — accumulates into `collectiveNumberOfStars`,
  drives a `ripple` motion on the billboard `StarStat` text + UIStroke fade.
* `GemCollected(position, amount)` — same flow on a separate trove + counter.

Each event uses its own [`Trove`](../src/ReplicatedStorage/Shared/Classes/Trove.luau)
instance so cleanup of tweens and connections happens deterministically when
the player stops collecting.

## Asset

The billboard part is `ReplicatedStorage.Assets.OrbsGainedPart`, parented near
the player on demand and reset back to invisible after the motion finishes.
