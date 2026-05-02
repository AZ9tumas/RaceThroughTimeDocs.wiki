# Race Through Time — Developer Wiki

Welcome to the **Race Through Time** developer wiki. This wiki is the canonical
reference for every crucial server-side and client-side script that powers the
game. It is intended for engineers maintaining or extending the codebase.

> If you are looking for the **player-facing** game, this is a Roblox racing /
> pet collection / progression game built on the [Knit] framework with
> [ProfileStore] persistence.

[Knit]: https://sleitnick.github.io/Knit/
[ProfileStore]: https://madstudioroblox.github.io/ProfileStore/

---

## How the wiki is organised

GitHub wikis are flat, so pages are prefixed by category:

| Prefix | Meaning |
| --- | --- |
| `Bootstrap-…` | Entry-point scripts that boot Knit on the server / client |
| `Service-…` | Server-side Knit services (`src/ServerScriptService/Services/`) |
| `Controller-…` | Client-side Knit controllers (`src/StarterPlayer/StarterPlayerScripts/Controllers/`) |
| `Architecture` | High-level overview of how the systems interact |

Use the **[Sidebar](_Sidebar)** for quick navigation.

---

## Architectural primer

```
                     ┌───────────────────────────┐
                     │   ProfileStore (DataStore) │
                     └─────────────┬──────────────┘
                                   │
                   ┌───────────────▼──────────────┐
                   │         DataService           │  ← Single source of truth
                   └───────────────┬──────────────┘
                                   │  Get / Update / FireDataReady
   ┌───────────────────────────────┼───────────────────────────────┐
   │            (server-side Knit Services)                        │
   │                                                                │
   │  PetService    EggService     TrackService   StarService       │
   │  RebirthService MonetizationService TradeService …             │
   └───────────────────────────────┬───────────────────────────────┘
                                   │  Knit Signals & RemoteFunctions
                   ┌───────────────▼──────────────┐
                   │       (Knit Controllers)      │
                   │                                │
                   │  UIController, PetController,  │
                   │  TrackController, …            │
                   └───────────────────────────────┘
```

* **Server is authoritative** for all currency, rewards, pets, and trades.
* **Clients render UI** and drive cosmetic / kinematic effects (pets following,
  star pickup tweens, track movement, transitions).
* **`InitUI`** (a global table on the client) is a thin shim that lets server
  signals bypass Knit and call directly into UI controllers.

For a deeper system map, see **[Architecture](Architecture)**.

---

## Top-level entry points

| Script | Side | Purpose |
| --- | --- | --- |
| [Bootstrap-KnitServerInit](Bootstrap-KnitServerInit) | Server | Loads all services and starts Knit |
| [Bootstrap-main](Bootstrap-main) | Server | Game loop run after Knit is started |
| [Bootstrap-KnitClientInit](Bootstrap-KnitClientInit) | Client | Loads all controllers and starts Knit |
| [Bootstrap-InitUI](Bootstrap-InitUI) | Client | Global handler bridge used by legacy RemoteEvents |

---

## Quick links

* **Data & persistence:** [Service-DataService](Service-DataService)
* **Pets & eggs:** [Service-PetService](Service-PetService) · [Service-EggService](Service-EggService) · [Controller-PetController](Controller-PetController) · [Controller-EggController](Controller-EggController)
* **Racing loop:** [Service-TrackService](Service-TrackService) · [Controller-TrackController](Controller-TrackController) · [Service-LapService](Service-LapService)
* **Currency loop:** [Service-StarService](Service-StarService) · [Service-LauncherService](Service-LauncherService) · [Service-RebirthService](Service-RebirthService)
* **Monetization:** [Service-MonetizationService](Service-MonetizationService) · [Service-PotionsService](Service-PotionsService) · [Service-SeasonPassService](Service-SeasonPassService)
* **Social:** [Service-TradeService](Service-TradeService) · [Service-LeaderboardService](Service-LeaderboardService)

---

## Conventions

* All services/controllers are created with `Knit.CreateService` / `Knit.CreateController`.
* Server-to-client communication uses `Knit.CreateSignal` exposed on the `Client` table.
* Persistent data lives **only** in `DataService`; no other service may write a
  `Profile` directly. Use `DataService:Update(player, key, mutator)`.
* Stats / configuration (pets, eggs, worlds, rebirths) live under
  `ReplicatedStorage.Modules.Stats` and `ReplicatedStorage.Modules.*Stats`.
