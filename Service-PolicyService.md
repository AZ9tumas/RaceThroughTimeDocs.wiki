# Service — PolicyService

**File:** [`src/ServerScriptService/Services/PolicyService.luau`](../src/ServerScriptService/Services/PolicyService.luau)

Wraps Roblox's `PolicyService:GetPolicyInfoForPlayerAsync` to enforce platform
compliance rules around **paid random items** (eggs, gem packs, luck
gamepasses) and **paid item trading**. Other services consult this before
allowing restricted actions.

## Fail-closed guarantee

If `GetPolicyInfoForPlayerAsync` throws or returns an unexpected value, the
player is treated as **fully restricted**. This keeps the game compliant even
during Roblox API outages.

## Policy info type

```luau
export type PolicyInfo = {
    ArePaidRandomItemsRestricted: boolean,
    IsPaidItemTradingAllowed:     boolean,
}
```

The cache stores one `PolicyInfo` per `UserId`. It is warmed on `PlayerAdded`
(via `task.spawn` to avoid blocking) and evicted on `PlayerRemoving`.

## API

| Method | Description |
| --- | --- |
| `IsPaidRandomAllowed(player) -> bool` | Returns `true` when `ArePaidRandomItemsRestricted == false`. Returns `false` if the player is not in `Players` (safety guard). |
| `IsPaidTradingAllowed(player) -> bool` | Returns `true` only when both `ArePaidRandomItemsRestricted == false` AND `IsPaidItemTradingAllowed == true`. |
| `GetPolicyInfo(player) -> PolicyInfo` | Returns the raw cached (or freshly fetched) policy table. |
| `PolicyService.Client:GetPolicyInfo(player) -> PolicyInfo` | Client endpoint — returns the calling player's own policy info so the client can hide restricted UI elements. |

## Integration with game systems

| Service | Restriction | Guard |
| --- | --- | --- |
| `EggService` | Paid random items | `IsPaidRandomAllowed` checked before egg purchase |
| `TradeService` | Paid item trading | `IsPaidTradingAllowed` checked on `RequestTrade` for both players |
| `MonetizationService` | Gamepasses / packs | `IsPaidRandomAllowed` checked before prompting purchases |

## Related

* [Controller-PolicyController](Controller-PolicyController) — client-side
  cache; calls `GetPolicyInfo` once in `KnitStart`.
* [Service-TradeService](Service-TradeService) — calls `IsPaidTradingAllowed`.
* [Service-EggService](Service-EggService) — calls `IsPaidRandomAllowed`.
