# Controller — PotionsController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/PotionsController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/PotionsController.luau)

Client-side cache and accessor for active potions, mirroring
[`PotionsService`](Service-PotionsService).

## Cache

`ActivePotions[name] = { Expiry, … }` — refreshed on `DataReady` and via the
`HasActivePotion` / `GetRemainingTime` signals.

## API

* `HasPotionEffect(name) -> bool` — fast read from the cache.
* `GetRemainingTime(name) -> number` — seconds left, `math.huge` for infinite
  duration.
* Used by other controllers (notably the multiplier display in
  [`CurrencyUIController`](Controller-CurrencyUIController)) to label boosts
  as `(POTION ACTIVE)`.
