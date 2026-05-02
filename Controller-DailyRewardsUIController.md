# Controller — DailyRewardsUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/DailyRewardsUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/DailyRewardsUIController.luau)

Binds `PlayerGui.NewUI.Frames.DailyRewards` to the
[`DailyRewardService`](Service-DailyRewardService) state.

## Layout

```
DailyRewards
└── ScrollingFrame
    └── DayN (per day)
        ├── Claim (TextButton)
        │   └── Title  ("Claim" / "Claimed" / "HH:MM:SS")
        ├── Title      ("Day N")
        ├── Reward     ("+$100K")
        ├── Icon
        └── CanvasGroup.Sunburst
```

## Three states per card

| State | Source | UIGradient sample (cached) |
| --- | --- | --- |
| `Claimed` (grey) | `ClaimedDays` contains N | from `Day1` template |
| `Claim` (green) | `Day == N` and `CanClaim` | from `Day2` template |
| `Locked` (red, `HH:MM:SS`) | otherwise | from `Day3` template |

Gradients are extracted once at init and stored under
`ReplicatedStorage.Cache.DailyRewardsCache` so each render only assigns
references — no instance churn per frame.

## Countdown driver

A single `RunService.Heartbeat` connection updates the locked-card timers,
but only while `DailyRewards.Visible == true`. Visibility is observed via
`GetPropertyChangedSignal("Visible")`.
