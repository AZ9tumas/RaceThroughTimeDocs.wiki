# Controller — CurrencyUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/CurrencyUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/CurrencyUIController.luau)

Renders all currency labels: **Cash**, **Gems**, **Fuel**, **Stars**, and the
**fuel multiplier**. Lives across two GUIs:

* `PlayerGui.NewUI.LeftSide.CoinsandGems` — Coins + Gems labels.
* `PlayerGui.NewUI.ActiveGameplay.Bottom` — Fuel + Stars + Multiplier.
* `PlayerGui.UI_Shop` (legacy) — Cash + Gems mirrored in the shop top bar.

## Animation

Each label is driven by a **[ripple](https://github.com/littensy/ripple) motion**
(`createObtainedMotion`) so values tween in over a few frames rather than
snapping. Numbers are formatted via
`ReplicatedStorage.Shared.Utils.Format.formatLargeNumber` (`1.2M`, `4.5B`, …).

## Public methods

* `UpdateCashUI(amount)` / `UpdateGemsUI(amount)` / `UpdateFuelUI(amount)` /
  `UpdateStarCount(amount)` — directly set targets, useful for legacy
  `InitUI` paths.
* `UpdateAllDisplays()` — re-reads `UIController:GetData()` and refreshes all
  four labels plus the multiplier (computed from equipped pets, rebirths, and
  active modifiers using `Stats` + `RebirthStats`).
