# Config — TutorialConfig

**File:** [`src/ReplicatedStorage/Configs/TutorialConfig.luau`](../src/ReplicatedStorage/Configs/TutorialConfig.luau)

Single source of truth for every **tunable number** used by the first-time
player tutorial. Designers can change any value here and the live tutorial
updates with no code changes required.

Both [`TutorialService`](Service-TutorialService) (server) and
[`TutorialController`](Controller-TutorialController) (client) read from this
module. [`TutorialSteps`](Config-TutorialSteps) references key names via
`TargetKey` and `WaitKey` fields so the engine never hard-codes numeric values.

## Values

### Completion targets

| Key | Default | Description |
| --- | --- | --- |
| `Step1OrbTarget` | `15` | Number of orbs the player must collect to complete Step 1. |
| `Step10FuelTarget` | `1500` | Fuel value the player must reach to complete Step 10. |

### Auto-advance wait timers (seconds)

Each explainer or celebration step waits this long before automatically
advancing to the next step.

| Key | Default | Used by step | Description |
| --- | --- | --- | --- |
| `Step2WaitSec` | `3` | Step 2 | Orb explainer hold time. |
| `Step5WaitSec` | `2` | Step 6 | Cash reward message hold time. |
| `Step8WaitSec` | `3` | Step 9 | Fuel-boost reveal hold time. |
| `Step11WaitSec` | `5` | Step 12 | Delay *after* Step 10 run ends before the time-travel hint appears (entry delay). |
| `Step12WaitSec` | `5` | Step 12 | How long the time-travel hint is shown. |
| `Step13WaitSec` | `5` | Step 13 | How long the "Tutorial Complete!" celebration is shown. |

### Proximity / world detection

| Key | Default | Description |
| --- | --- | --- |
| `TrackProximityStuds` | `10` | Distance (studs) within which the player is considered "at the track entrance" for the server-side Step 3 proximity check. |

## How keys are consumed

`TutorialSteps` step definitions reference config keys by name:

```lua
-- Example: Step 1 counter uses Step1OrbTarget
Counter    = { Kind = "Orbs", TargetKey = "Step1OrbTarget" },
Completion = { Kind = "Orbs", TargetKey = "Step1OrbTarget" },
```

`TutorialService` resolves `TutorialConfig[step.Completion.TargetKey]` to get
the numeric threshold. `TutorialController` resolves
`TutorialConfig[step.Counter.TargetKey]` for the counter pill label.

## Related

* [Config-TutorialSteps](Config-TutorialSteps) — references key names.
* [Service-TutorialService](Service-TutorialService) — reads targets and timers.
* [Controller-TutorialController](Controller-TutorialController) — reads counter targets.
