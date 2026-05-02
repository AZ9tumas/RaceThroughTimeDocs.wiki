# Controller — TradeController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/TradeController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/TradeController.luau)

Thin client wrapper around [`TradeService`](Service-TradeService).
[`TradeUIController`](Controller-TradeUIController) consumes this API so UI
code never talks to the service directly.

## Methods

| Method | Forwards to |
| --- | --- |
| `RequestTrade(otherPlayer)` | `TradeService:RequestTrade` |
| `CancelOutgoingRequest()` | `TradeService:CancelOutgoingRequest` |
| `AcceptRequest(fromPlayer)` / `DeclineRequest(fromPlayer)` | `TradeService:AcceptTradeRequest` / `DeclineTradeRequest` |
| `OfferPet(petIndex)` / `RemovePet(petIndex)` | `TradeService:OfferItem` / `RemoveItem` |
| `LockIn()` / `Unlock()` | `TradeService:LockIn` / `Unlock` |
| `Accept()` / `CancelTrade()` | `TradeService:Accept` / `CancelTrade` |

## Local signals

Re-emitted from the service signals so UI can subscribe with sane names:
`OnTradeStarted`, `OnTradeEnded`, `OnOfferUpdated`, `OnLockedIn`,
`OnAccepted`, `OnCompleted`.
