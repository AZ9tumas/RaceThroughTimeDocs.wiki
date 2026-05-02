# Service — TradeService

**File:** [`src/ServerScriptService/Services/TradeService.luau`](../src/ServerScriptService/Services/TradeService.luau)

Player-to-player **pet trading**. The service owns the trade state machine and
exchanges inventory rows atomically when both players accept.

## Flow

```
P1.RequestTrade(P2)
   └── TradeRequestReceived → P2
P2.AcceptTradeRequest(P1)
   └── TradeStarted → both
loop:
   X.OfferItem(petIndex) / RemoveItem(petIndex)
       └── TradeOfferUpdated → both
X.LockIn() — once locked, X cannot modify offers
   └── TradeLockedIn → both
once both LockedIn:
   X.Accept()
       └── TradeAccepted → both
   once both Accepted:
       └── pets exchanged in DataService:Update
       └── TradeCompleted → both with received pets
either side can:
   X.CancelTrade() → TradeEnded(reason)
```

## Anti-griefing rules

* A player has **at most one outgoing request** at a time. Sending a second
  request automatically cancels the first.
* A player cannot send/accept a request while in an active trade session.
* `Profile.Meta.Settings.TradingEnabled = false` disables incoming requests
  entirely.

## State containers

* `OutgoingRequests` — `[fromUserId] = TradeRequest`
* `IncomingRequests` — `[toUserId] = { [fromUserId] = TradeRequest }`
* `ActiveTrades` — `[userId] = TradeSession` (both players index the same
  session object)

## Atomic exchange

Pet exchange uses two `DataService:Update` calls — one per player — both
ordered to **insert before remove** so a server crash mid-trade can never
duplicate a pet. The service refuses to start the exchange if any offered
index has gone stale (which can happen if the player merges or deletes a pet
mid-trade — the lock-in step is the snapshot point).

## Client signals

`TradeRequestReceived`, `TradeRequestCancelled`, `TradeStarted`, `TradeEnded`,
`TradeOfferUpdated`, `TradeLockedIn`, `TradeAccepted`, `TradeCompleted`.

## Related

* [Controller-TradeController](Controller-TradeController) — thin client API.
* [Controller-TradeUIController](Controller-TradeUIController) — UI binding.
