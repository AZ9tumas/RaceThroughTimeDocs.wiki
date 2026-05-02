# Service — SettingsService

**File:** [`src/ServerScriptService/Services/SettingsService.luau`](../src/ServerScriptService/Services/SettingsService.luau)

Persistent **player settings**. The full settings live in
`Profile.Data.Meta.Settings`.

## Schema

```
VALID_SETTINGS = {
  Music           = "boolean",
  SFX             = "boolean",
  HidePets        = "boolean",
  TradingEnabled  = "boolean",
}
```

## Client RemoteFunctions

* `UpdateSetting(key, value) -> (success, errorMessage?)` — type-checks
  against `VALID_SETTINGS` then writes via `DataService:Update`. Calls
  `FireDataReady` afterwards.
* `GetSettings() -> table | nil` — convenience read.

## Related

* [Controller-SettingsController](Controller-SettingsController) — UI
  bindings and inverted display state for `HidePets` (renders as
  `ShowYourBrainrots`).
* [Service-TradeService](Service-TradeService) — reads `TradingEnabled`.
* [Controller-SoundController](Controller-SoundController) — reads `Music`,
  `SFX`.
