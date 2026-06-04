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

## Policy compliance

Both players are checked against [`PolicyService`](Service-PolicyService)
before a trade can be requested or accepted:

```lua
if not PolicyService:IsPaidTradingAllowed(player) then
    return false, "Trading is not available for your account"
end
```

A player whose Roblox account has `IsPaidItemTradingAllowed = false` (or
`ArePaidRandomItemsRestricted = true`) **cannot** initiate or accept any trade.
This check is server-side and cannot be bypassed by the client.

## `TradeSession` type

```luau
export type TradeSession = {
    Player1:          Player,
    Player2:          Player,
    Player1Offers:    { TradeOffer },
    Player2Offers:    { TradeOffer },
    Player1LockedIn:  boolean,
    Player2LockedIn:  boolean,
    Player1Accepted:  boolean,
    Player2Accepted:  boolean,
    CreatedAt:        number,
}

export type TradeOffer = {
    PetIndex: number,  -- index in player's PetInventory
    PetData:  any,     -- deep-copy of pet data for display
}
```

When offers change, `ResetAcceptance` clears both `Accepted` flags so neither
player can skip reviewing updated offers.

## Client signals

| Signal | Payload | Description |
| --- | --- | --- |
| `TradeRequestReceived` | `(fromPlayer)` | A trade request arrived. |
| `TradeRequestCancelled` | `(fromPlayer)` | The request was withdrawn. |
| `TradeStarted` | `(otherPlayer)` | Trade session opened. |
| `TradeEnded` | `(reason: string)` | Session closed (any cause). |
| `TradeOfferUpdated` | `(myOffers, theirOffers)` | Either side changed their offer. |
| `TradeLockedIn` | `(playerWhoLocked)` | One player locked in. |
| `TradeAccepted` | `(playerWhoAccepted)` | One player accepted. |
| `TradeCompleted` | `(receivedPets: {any})` | Trade settled; payload is incoming pets. |

## Related

* [Service-PolicyService](Service-PolicyService) — trading restriction checks.
* [Controller-TradeController](Controller-TradeController) — thin client API.
* [Controller-TradeUIController](Controller-TradeUIController) — UI binding.
