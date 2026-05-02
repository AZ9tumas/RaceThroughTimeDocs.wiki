# Service — DailyRewardService

**File:** [`src/ServerScriptService/Services/DailyRewardService.luau`](../src/ServerScriptService/Services/DailyRewardService.luau)

Sequential daily-reward system, mirrored from the
[`mpp/DailyRewardsService`](https://github.com/AZ9tumas/mpp) reference
implementation.

## State

`Profile.Data.DailyReward = { Day, LastClaim, ClaimedDays }`

* `Day` — next claimable day index `1..#Rewards`. After the last day is
  claimed, wraps back to `1` and `ClaimedDays` is reset.
* `LastClaim` — `os.time()` of last successful claim. Player must wait
  `24 * 3600` seconds before the next one.
* `ClaimedDays` — array of day numbers already claimed in the current cycle.

## Reward source

[`ReplicatedStorage.Modules.DailyRewards`](../src/ReplicatedStorage/Modules/DailyRewards.luau)
exports a list of `{ Cash, … }` rewards keyed by day.

## Public methods

* `GetStateForPlayer(player)` — read-only state; client renders directly.
* `CanClaim(player) -> (bool, dayNumber)`
* `ClaimReward(player) -> (rewardData?, day?, claimedDaysAfter?)` — applies
  the reward via `DataService:Update` then advances `Day`.

## Related

* [Controller-DailyRewardsUIController](Controller-DailyRewardsUIController)
  — renders the day cards and countdown.
