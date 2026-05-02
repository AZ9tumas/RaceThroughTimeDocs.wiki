# Architecture Overview

## Framework

The codebase uses **[Knit](https://sleitnick.github.io/Knit/)** — a service /
controller framework on top of Roblox. The entire client-server contract is
expressed as Knit **services** (server) and **controllers** (client). They
communicate through:

| Mechanism | Direction | Used for |
| --- | --- | --- |
| `Knit.CreateSignal` (Client table) | Server → Client | Push events (e.g. `DataReady`, `SpawnStar`) |
| Server method on `Client` sub-table | Client → Server | Player-initiated requests (e.g. `RequestTrade`) |
| `Knit.CreateSignal` on a controller | n/a — local pubsub | Cross-controller decoupling |

Folder layout:

```
src/
├── ServerScriptService/
│   ├── KnitServerInit.server.luau   ← entry point
│   ├── main.luau                    ← post-Knit-start loop
│   ├── Modules/                     ← ProfileStore, DevProducts
│   └── Services/                    ← all Knit services
├── StarterPlayer/StarterPlayerScripts/
│   ├── KnitClientInit.client.luau   ← entry point
│   ├── InitUI.luau                  ← legacy bridge, see Bootstrap-InitUI
│   └── Controllers/                 ← all Knit controllers
└── ReplicatedStorage/
    ├── Packages/                    ← Knit, Promise, Signal, etc.
    ├── Modules/                     ← shared config (Stats, RebirthStats, …)
    ├── RE/                          ← legacy RemoteEvents
    └── Shared/                      ← classes (Trove, ripple), utils
```

## Data flow

1. Player joins → `KnitServerInit` boots → `DataService.PlayerAdded` loads a
   `ProfileStore` profile.
2. Once loaded, `DataService` fires the `DataReady` client signal carrying a
   snapshot of `Profile.Data`. Controllers re-render UI based on that snapshot.
3. Mutations always flow through `DataService:Update(player, key, mutator)` —
   this is the only place that touches the profile.
4. Side-effecting domains (rewards, pets, currency) live in their own service
   and call into `DataService` for persistence.

## Critical loops

### Track run loop

```
TrackController (client)        TrackService (server)
   │                                │
   │  RequestStartRun ──────────────▶
   │ ◀──────────── TrackStarted     │
   │  (binds RenderStep,            │
   │   moves character along arc,   │
   │   collects stars locally)      │
   │  RequestEndRun ────────────────▶
   │ ◀──────────── TrackEnded       │
   │             rewards applied,   │
   │             world unlock check │
```

* Client owns motion (60Hz) → no replication lag.
* Server validates total distance, applies multipliers, persists.
* `LapService` mirrors lap percentage into `ReplicatedStorage.PlayerLaps` so
  any client can render leaderboards without a remote round-trip.

### Pet / Star / Fuel loop

* Pets live as inventory rows in `Profile.Data.Inventory.PetInventory`.
* `StarService` spawns stars on a per-player schedule and pushes spawn signals
  to the owning client.
* `PetController` runs the **client** pet AI: pets follow the local player and
  collect stars in range. Collection is sent to `StarService` which validates
  proximity, mutates `Stats.Stars` via `DataService`, and recomputes `Fuel`.
* `Fuel = Stars × Σ(multipliers)` where multipliers come from pets, rebirths,
  potions, gamepasses, and server-wide bonuses.

### Rebirth loop

`RebirthService:PerformRebirth` resets `Stars` and `Fuel`, spends `Cash`, grants
permanent multiplier(s) and bonus rewards (gems, world unlocks, free pet),
respecting the `KeepPets` flag in `Modules.RebirthStats`.

## Configuration sources of truth

| File | Owns |
| --- | --- |
| `ReplicatedStorage.Modules.Stats` | Pets, eggs, worlds, fuel, sprint speeds, arena centers |
| `ReplicatedStorage.Modules.RebirthStats` | Rebirth tiers, multipliers, bonuses |
| `ReplicatedStorage.Modules.PetMergeStats` | Pet merge tiers |
| `ReplicatedStorage.Modules.SeasonPassConfig` | Season pass tiers, XP curve |
| `ReplicatedStorage.Modules.DailyRewards` | Daily reward day-by-day config |
| `ReplicatedStorage.GamePassIds` | Gamepass id table |
| `ServerScriptService.Modules.DevProducts` | Dev product receipts |

## Anti-cheat / validation principles

* All currency mutations are server-side.
* All Knit `Client:` methods validate types and rate-limit per player
  (`SeasonPassService`, `TrackService` use explicit cooldowns).
* `MonetizationService:HasGamePass` is the only way to check ownership;
  `MonetizationController.OwnedPasses` is a cached mirror updated via signal.
