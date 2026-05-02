# Bootstrap — KnitServerInit

**File:** [`src/ServerScriptService/KnitServerInit.server.luau`](../src/ServerScriptService/KnitServerInit.server.luau)

The server entry point. Runs once on server start.

## Responsibilities

1. **Stage UI assets.** Moves every `ScreenGui` from `StarterGui` into
   `ReplicatedStorage.Assets.Interface.PlayerGui`. This avoids an avalanche of
   `WaitForChild` calls on the client — the client copies these GUIs back into
   `PlayerGui` after `game:IsLoaded()` fires (see
   [Bootstrap-KnitClientInit](Bootstrap-KnitClientInit)).
2. **Register all services** by calling
   `Knit.AddServices(ServerScriptService.Services)`. Every `*.luau` in
   `Services/` is auto-registered.
3. **Start Knit** and, on success, run [`main`](Bootstrap-main).

## Failure modes

* If a service errors during `KnitInit`/`KnitStart`, the catch-block prints
  `[Knit]: Server failed to start` and the server sits idle — players will
  never receive `DataReady`. Always check the **Output** window first.

## Adding a new service

1. Drop the module under `src/ServerScriptService/Services/`.
2. Implement `Knit.CreateService { Name = "...", Client = { ... } }`.
3. No further wiring is required — `Knit.AddServices` picks it up automatically.
