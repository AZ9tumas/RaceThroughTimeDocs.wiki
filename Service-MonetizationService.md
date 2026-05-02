# Service — MonetizationService

**File:** [`src/ServerScriptService/Services/MonetizationService.luau`](../src/ServerScriptService/Services/MonetizationService.luau)

Single point of truth for **gamepass ownership** and **dev-product receipts**.

## Gamepasses

Defined in [`ReplicatedStorage.GamePassIds`](../src/ReplicatedStorage/GamePassIds.luau).
On player join, the service calls `MarketplaceService:UserOwnsGamePassAsync`
for every gamepass and caches the result in `PlayerGamePasses[userId]`.

`HasGamePass(player, name)` returns `(debugOverride OR cached)`. The debug
override is set via the Studio-only `SetDebugGamePass` remote and is
**additive** — useful for testing the ownership path without owning the pass.

### Convenience helpers

* `GetStarsMultiplier(player)` — `2` if `DoubleStars`, else `1`.
* `IsStudio` — exposed to clients so the debug controllers can hide buttons in
  live games.

## Dev products

Receipts live in
[`ServerScriptService.Modules.DevProducts`](../src/ServerScriptService/Modules/DevProducts.luau)
which exports an `Ids` table keyed by name plus per-product `OnGranted`
handlers. `MonetizationService` wires
`MarketplaceService.ProcessReceipt` to that table.

## Client signals

* `GamePassOwnershipChanged : (gamePassName, owned)` — fired on purchase **and**
  on debug toggle so [`MonetizationController`](Controller-MonetizationController)
  can refresh its cache without polling.

## Related

* [Controller-MonetizationController](Controller-MonetizationController) —
  cache mirror.
* [Service-EggService](Service-EggService), [`StarService`](Service-StarService),
  [`PetService`](Service-PetService) all consult `HasGamePass` for their
  inventory caps and probability bumps.
