# Controller — RebirthUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/RebirthUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/RebirthUIController.luau)

Renders the **Rebirth** panel: requirements, rewards, and the rebirth button.

## UI references

```
UI = {
  Buttons        = { Open, Close, Rebirth },
  WarningTitle   = TextLabel,        -- e.g. "Need 1.5T more Cash"
  RequirementsHolder = Frame,         -- list of requirements
  RewardsHolder      = Frame,         -- list of rewards
}
```

## Number formatting

Uses a local `FormatCash(n)` helper that returns suffixes up to `Qi`
(quintillion). Keep this in sync with
[`CurrencyUIController`](Controller-CurrencyUIController) when adding new
suffixes.

## Refresh triggers

* `DataReady` — recompute requirements vs. current cash.
* `RebirthService.RebirthAvailable` — flash the rebirth button.
* `RebirthService.RebirthCompleted` — close the panel and play the
  black-screen transition via
  [`TransitionController`](Controller-TransitionController).
