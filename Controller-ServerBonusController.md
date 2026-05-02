# Controller — ServerBonusController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/ServerBonusController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/ServerBonusController.luau)

Local cache for [`ServerBonusService`](Service-ServerBonusService).

## API

* `IsBonusEnabled(name) -> bool` — pure cache read.

## Sync

`BonusCache[name] = bool` is populated on join (`GetEnabledBonuses`) and kept
in sync via the `BonusUpdated` signal. UI controllers showing the active
bonuses banner (e.g. inside the egg shop or as a toast) consume this
controller rather than calling the server.
