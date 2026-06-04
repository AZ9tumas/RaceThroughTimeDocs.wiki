# Config — TutorialSteps

**File:** [`src/ReplicatedStorage/Configs/TutorialSteps.luau`](../src/ReplicatedStorage/Configs/TutorialSteps.luau)

Declarative definition of the **entire tutorial flow**. Both
[`TutorialService`](Service-TutorialService) and
[`TutorialController`](Controller-TutorialController) read this single ordered
list, so the tutorial is fully data-driven. Adding, removing, or reordering
steps only requires editing this file — no engine code changes are required.

## Step schema

```lua
{
  Id        = number,                  -- 1-based, contiguous, ordered

  Message   = string | function(ctx),  -- Banner text.
                                       -- ctx = { Config = TutorialConfig, ...payload }
                                       -- Payload fields: PetName, OldFuel, NewFuel.
                                       -- Dynamic messages are resolved server-side for
                                       -- the ShowStep payload, and again client-side
                                       -- by resolveMessage().

  Pointer   = { Kind = string },       -- Optional on-screen / in-world pointer.

  Counter   = {                        -- Optional progress pill.
    Kind      = "Orbs" | "Fuel",
    TargetKey = string,                -- Key into TutorialConfig.
  },

  Completion = {                       -- How TutorialService decides the step is done.
    Kind     = "Orbs" | "Fuel" | "Wait" | "ProximityTrack"
             | "RunStart" | "RunEnd"   | "EggPurchased"
             | "PetEquipped" | "Overdrive" | "Final",
    TargetKey = string?,               -- For Orbs / Fuel.
    WaitKey   = string?,               -- For Wait (seconds from TutorialConfig).
  },

  Celebrate     = boolean?,            -- Play confetti + fanfare on client (Step 13).
  FlashCash     = boolean?,            -- Flash the cash counter (Step 6).
  EntryDelayKey = string?,             -- Config key: seconds to wait BEFORE showing
                                       -- the step (used by Step 12 post-run delay).
}
```

## The 14-step sequence

| Step | Message (summary) | Pointer | Completion |
| --- | --- | --- | --- |
| 1 | "Collect 15 orbs to start!" | `WorldOrb` | `Orbs` (15) |
| 2 | "Orbs power up your speed!" | `UIFuel` | `Wait` (3 s) |
| 3 | "Walk to the track!" | `WorldTrack` | `ProximityTrack` (10 studs) |
| 4 | "Press RUN to start running!" | `UIRun` | `RunStart` |
| 5 | "You're racing! Run as far as you can!" | `None` | `RunEnd` |
| 6 | "Great! You earned cash!" | `UICash` | `Wait` (2 s) — `FlashCash = true` |
| 7 | "Get your first egg here!" | `WorldEgg` | `EggPurchased` |
| 8 | "Equip `{petName}`! Pets help you run further!" | `UIEquip` | `PetEquipped` |
| 9 | "Your fuel went from `{oldFuel}` to `{newFuel}`!" | `UIFuel` | `Wait` (3 s) |
| 10 | "Collect orbs until you hit `{target}` fuel!" | `WorldOrb` | `Fuel` (1500) |
| 11 | "Run again! You'll unlock OVERDRIVE!" | `WorldTrack` | `Overdrive` |
| 12 | "Run fast enough to travel through time!" | `None` | `Wait` (5 s) — entry delay 5 s |
| 13 | "Tutorial Complete!" | `None` | `Wait` (5 s) — `Celebrate = true` |
| 14 | *(no message)* | `None` | `Final` (marks complete, hides UI) |

### Dynamic message context (`ctx`)

| Step | Extra payload fields |
| --- | --- |
| 8 | `PetName` — name of the most recently acquired pet. |
| 9 | `OldFuel` — fuel before equipping; `NewFuel` — fuel after. |
| 10 | *(no extra fields; uses `ctx.Config.Step10FuelTarget` directly)* |

## Public API exported by the module

| Symbol | Description |
| --- | --- |
| `GetStep(id) -> step?` | Returns the step definition for `id`, or `nil` if not found. |
| `Count` | Total number of steps (14). |
| `FormatCommas(n) -> string` | Formats a number with thousands separators (`1500` → `"1,500"`). |

## Related

* [Config-TutorialConfig](Config-TutorialConfig) — all numeric targets / timers referenced by `TargetKey` / `WaitKey`.
* [Config-TutorialTheme](Config-TutorialTheme) — visual identity used by the controller.
* [Service-TutorialService](Service-TutorialService) — engine that executes this definition.
* [Controller-TutorialController](Controller-TutorialController) — renderer that draws each step.
