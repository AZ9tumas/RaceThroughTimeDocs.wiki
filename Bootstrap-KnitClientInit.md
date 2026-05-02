# Bootstrap — KnitClientInit

**File:** [`src/StarterPlayer/StarterPlayerScripts/KnitClientInit.client.luau`](../src/StarterPlayer/StarterPlayerScripts/KnitClientInit.client.luau)

The client entry point. Runs once per player on join.

## Responsibilities

1. **Wait for `game:IsLoaded()`** so that all assets in `ReplicatedStorage`
   (specifically the `Assets.Interface.PlayerGui` staged by the server, see
   [Bootstrap-KnitServerInit](Bootstrap-KnitServerInit)) are guaranteed to
   exist.
2. **Re-parent staged GUIs** out of `ReplicatedStorage.Assets.Interface.PlayerGui`
   into the player’s `PlayerGui`. Sets `ResetOnSpawn = false` on every
   `ScreenGui` so UI persists through respawns.
3. **Register all controllers** with
   `Knit.AddControllers(script.Parent.Controllers)`.
4. **Start Knit**, and on success notify
   `AssetLoaderController:OnKnitServicesReady()` so the loading screen can
   close.

## Adding a new controller

1. Drop the module under `Controllers/`.
2. Use `Knit.CreateController { Name = "..." }` exactly as the existing files do.
3. No registry to update.
