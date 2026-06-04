# Controller — PolicyController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/PolicyController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/PolicyController.luau)

Client-side **cache** of the player's Roblox policy info. Fetches once from
[`PolicyService`](Service-PolicyService) in `KnitStart` and holds the result
for the session. Other controllers that depend on policy info should call
`WaitForReady()` before checking restriction state.

## Fail-closed default

Before the fetch completes, all `IsRestricted()` / `IsTradingRestricted()`
calls return **restricted** (`true`). This mirrors the server's fail-closed
guarantee and prevents a race condition from briefly allowing restricted
actions.

## API

| Method | Return | Description |
| --- | --- | --- |
| `IsReady() -> bool` | `boolean` | `true` once the policy fetch has completed (success or failure). |
| `WaitForReady() -> PolicyInfo` | `PolicyInfo` | Yields on `PolicyReady` signal if not yet ready; returns the cached info immediately otherwise. |
| `GetInfo() -> PolicyInfo` | `PolicyInfo` | Returns the cached info (or the fail-closed default if not yet ready). |
| `IsRestricted() -> bool` | `boolean` | `true` when `ArePaidRandomItemsRestricted == true`. |
| `IsTradingRestricted() -> bool` | `boolean` | `true` when restricted OR `IsPaidItemTradingAllowed == false`. |

## `PolicyReady` signal

`PolicyController.PolicyReady` is a `Signal` that fires with the `PolicyInfo`
table once the fetch settles. Controllers that need to react to the policy
result (e.g. hide egg buy buttons) should connect to this signal.

## Type

```luau
export type PolicyInfo = {
    ArePaidRandomItemsRestricted: boolean,
    IsPaidItemTradingAllowed:     boolean,
}
```

## KnitStart

`task.spawn` calls `PolicyService:GetPolicyInfo()` asynchronously. On
success, `_info` is set and `_ready` flipped to `true`. On failure, the
fail-closed default is stored. `PolicyReady` fires in both cases.

## Related

* [Service-PolicyService](Service-PolicyService) — server authority.
* [Controller-TradeUIController](Controller-TradeUIController) — uses
  `IsTradingRestricted()` to hide the trade button.
* [Controller-ShopUIController](Controller-ShopUIController) — uses
  `IsRestricted()` to hide egg / gem purchase buttons.
