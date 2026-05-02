# Controller — MonetizationController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/MonetizationController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/MonetizationController.luau)

Client-side **mirror** of [`MonetizationService`](Service-MonetizationService).

## Cache

`OwnedPasses[name] = bool` — populated on join via
`MonetizationService:GetPlayerPasses` and kept in sync via the
`GamePassOwnershipChanged` signal. **Never poll** the server — `HasGamePass`
on the client just reads this cache.

## API

* `HasGamePass(name) -> bool`
* `GamePassChanged : Signal` — local-pubsub signal fired whenever the cache
  changes, used by UI controllers (egg shop, inventory `+` buttons, …).
* `SetDebugGamePass(name, owned)` — Studio-only override; calls the server
  which fires `GamePassOwnershipChanged` back, updating the cache via the
  same path real purchases take.

## Studio detection

`IsStudio` is resolved on first use via `MonetizationService:IsStudio` and
memoised so debug controls hide cleanly in live games.
