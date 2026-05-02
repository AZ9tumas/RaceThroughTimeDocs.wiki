# Service — ServerBonusService

**File:** [`src/ServerScriptService/Services/ServerBonusService.luau`](../src/ServerScriptService/Services/ServerBonusService.luau)

Time-limited **server-wide buffs** ("Luck Party", "Points Party", …) that
affect every player on the same server.

## Bonus definition

```lua
ServerBonusService.Bonuses.LuckParty = {
  Name = "Server Luck Party",
  Duration = 2 * 60,
  OnEnabled = function() … end,
}
```

* `EnableBonus(definition)` flips the in-memory flag and schedules a
  `task.delay(Duration, …)` to disable it. `ExpiryTimers` and a monotonic
  `NextTimerId` defend against race conditions when the same bonus is enabled
  twice in quick succession (only the latest timer wins).
* `DisableBonus(definition)` clears the flag immediately.
* `IsBonusEnabled(name)` — fast read used by [`EggService`](Service-EggService),
  [`StarService`](Service-StarService), …

On enable / disable, `DataService:FireDataReady` is broadcast to refresh every
client UI that depends on the bonus.

## Client signal

`BonusUpdated : (name, enabled, expiresAt)` — read by
[`ServerBonusController`](Controller-ServerBonusController).
