# Controller — SettingsController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/SettingsController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/SettingsController.luau)

Binds `PlayerGui.NewUI.Frames.Settings`. Each row in the scrolling frame is a
single setting toggle (`Bool` TextButton) whose `Title` reads `"ON"` / `"OFF"`
and whose `UIStroke` colour reflects the current value.

## Row mapping

```
SETTING_ROW_MAPPING = {
  ShowYourBrainrots     = { StorageKey = "HidePets",       Inverted = true  },
  IncomingTradeRequests = { StorageKey = "TradingEnabled", Inverted = false },
  Music                 = { StorageKey = "Music",          Inverted = false },
  SFX                   = { StorageKey = "SFX",            Inverted = false },
}
```

`Inverted = true` means the displayed ON state corresponds to the underlying
storage value being `false`. Used so that `HidePets = false` is displayed as
`ShowYourBrainrots = ON`, which is more intuitive in the UI.

## Persistence

On click, the controller calls
`SettingsService:UpdateSetting(StorageKey, value)`. The server validates,
writes through `DataService:Update`, fires `DataReady`, and the controller
re-renders.

## Side effects

* `Music` / `SFX` updates flow through to
  [`SoundController`](Controller-SoundController) which mutes the relevant
  sound groups.
* `HidePets` flows into [`PetController`](Controller-PetController).
* `TradingEnabled` is read by [`TradeService`](Service-TradeService) when an
  inbound request arrives.
