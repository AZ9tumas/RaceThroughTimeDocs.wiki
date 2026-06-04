# Service — TutorialService

**File:** [`src/ServerScriptService/Services/TutorialService.luau`](../src/ServerScriptService/Services/TutorialService.luau)

Authoritative engine for the **first-time-player tutorial**. Owns the
per-player state machine, persists progress on every transition, drives the
client purely through Knit signals, and acts as the single source of truth
for **action locking** (eggs, equipping, world travel).

The flow is defined declaratively in `ReplicatedStorage.Configs.TutorialSteps`
— this service is generic and contains no step-specific content. It can be
removed by deleting the service, its config, and
[`TutorialController`](Controller-TutorialController) without breaking any
other system (all hook calls are guarded with `pcall`).

## State machine

Each player has a `State` table:

| Field | Type | Description |
| --- | --- | --- |
| `Step` | `number` | Currently active step (1-based). |
| `Complete` | `bool` | Tutorial finished. All actions unlocked. |
| `OrbProgress` | `number` | Accumulated orb collects toward step counter target. |
| `FuelProgress` | `number` | Accumulated fuel toward step counter target. |
| `token` | `number` | Incremented on every step change; invalidates stale async watchers. |
| `activeStepId` | `number?` | The step currently shown (nil while an entry delay is pending). |
| `payload` | `table` | Extra data forwarded with `ShowStep` (pet name, old fuel, etc.). |
| `fuelBeforeEquip` | `number` | Captured entering step 7; step 9 uses it to show fuel delta. |
| `lastPetName` | `string?` | Most recently acquired pet name (shown in step 8 message). |

## Lifecycle

### `initPlayer(player)`

Called from `KnitStart` once the player's profile is ready. Reads
`DataService:Get(player, "Tutorial")` and restores `Step`, `Complete`,
`OrbProgress`, `FuelProgress`.

**Skip guards:**

* Players with existing gameplay progress (`MaxDistanceTraveled > 0`,
  `Rebirths > 0`, or a non-empty pet inventory) have the tutorial
  auto-completed — they are exempt even if `Tutorial.Complete` is not set.
* Players who already have `Cash > 0` and are still on step < 6 are advanced
  directly to step 6 (they have completed at least one run).

### `startStep(player, stepId)`

1. Increments `state.token` to invalidate all prior async watchers.
2. Runs any **pre-entry side effects** (e.g. capturing `fuelBeforeEquip` at step 7).
3. After an optional `EntryDelayKey` pause, fires `ShowStep` to the client,
   calls `pushProgress`, and arms the completion condition via `armCompletion`.

### `armCompletion(player, step, token)`

Wires the server-owned completion conditions:

| `Completion.Kind` | Mechanism |
| --- | --- |
| `Wait` | `task.delay` for `TutorialConfig[WaitKey]` seconds, then `advance`. |
| `ProximityTrack` | Polling loop (0.25 s) — `isPlayerNearTrack` — advances when within `TrackProximityStuds`. |
| `Final` | Immediately calls `completeTutorial`. |
| `Orbs` / `Fuel` / `RunStart` / `RunEnd` / `EggPurchased` / `PetEquipped` / `Overdrive` | Driven by the `On*` hooks below. |

### `completeTutorial(player)`

Sets `Complete = true`, increments `token`, persists, fires `HideTutorial`.

## Persistence

`persist(player)` calls `DataService:Update(player, "Tutorial", ...)` on
**every step transition and counter increment**. `ProfileStore` autosaves the
profile, so progress is captured the moment it changes.

## Public hooks (called by other services)

| Hook | Trigger |
| --- | --- |
| `OnOrbCollected(player)` | Called by `StarService` when the player collects a star/orb. Increments `OrbProgress` and advances when the target is met. |
| `OnFuelChanged(player, newFuel)` | Called when `Stats.Fuel` changes. Advances when `FuelProgress >= target`. |
| `OnRunStarted(player)` | Called by [`TrackService`](Service-TrackService) after a run starts. Advances step if kind is `RunStart` or `ProximityTrack`; client-remote variant skips to step 5. |
| `OnRunEnded(player)` | Called by `TrackService` on normal end and early world unlock. Advances step if kind is `RunEnd`. |
| `OnRunCancelled(player)` | Called by `TrackService` on cancel. If the player is still on step ≤ 5, resets back to step 3 (go back to gate). |
| `OnEggPurchased(player, petEntry)` | Called by `EggService`. Stores `lastPetName`; advances if kind is `EggPurchased`. |
| `OnPetEquipped(player, petData)` | Called by `PetService`. Advances if kind is `PetEquipped`. |
| `OnOverdriveActivated(player)` | Called by `TrackController` (client remote). Advances if kind is `Overdrive`. |

All hooks are guarded — callers wrap them in the `notifyTutorial` helper:

```lua
local function notifyTutorial(method, ...)
    local ok, svc = pcall(function() return Knit.GetService("TutorialService") end)
    if ok and svc and svc[method] then svc[method](svc, ...) end
end
```

## Action locking

`IsActionAllowed(player, actionKey) -> boolean`

Returns `false` and fires `Nudge` to the client when the tutorial step
hasn't reached the required gate:

| Action key | Allowed from step |
| --- | --- |
| `"Egg"` | step ≥ 7 |
| `"Equip"` | step ≥ 8 |
| `"Travel"` | never during tutorial |

## Client signals

| Signal | Payload | Purpose |
| --- | --- | --- |
| `ShowStep` | `(stepId, payload)` | Render the specified step. |
| `StepProgress` | `(stepId, current, target)` | Update the counter pill. |
| `HideTutorial` | — | Tear down all tutorial UI. |
| `Nudge` | `(actionKey)` | Pulse the banner to say "follow the tutorial". |

## Client RPC

`TutorialService.Client:RequestSync(player)` — lets a (re)joining client pull
the currently-active step so it can render immediately without waiting for the
next `ShowStep` push. Returns `{ Complete, Step?, Payload? }`.

## Related

* [Controller-TutorialController](Controller-TutorialController) — renders all tutorial UI.
* [Service-TrackService](Service-TrackService) — calls `OnRunStarted` / `OnRunEnded`.
