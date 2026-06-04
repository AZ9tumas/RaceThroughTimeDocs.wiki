# Bootstrap — CmdrBootstrap (Server)

**File:** [`src/ServerScriptService/CmdrBootstrap.server.luau`](../src/ServerScriptService/CmdrBootstrap.server.luau)

Server-side initialisation of the **Cmdr** admin command framework. Runs once
at server start, before `KnitServerInit`.

## Responsibilities

1. **Requires Cmdr** from `ServerScriptService.Cmdr` (the Cmdr library package
   installed via Wally / Aftman).
2. **Registers built-in commands** — `Cmdr.Registry:RegisterDefaultCommands()`
   installs Cmdr's standard command set (`help`, `kill`, `teleport`,
   `spectate`, etc.).
3. **Registers custom commands** — scans
   `ServerScriptService/Cmdr/Commands/` and registers every module found
   there via `RegisterCommandsIn`.
4. **Installs the access-control hook** — `"BeforeRun"` fires before any
   command executes. If the executor's `UserId` is not in
   `ALLOWED_USER_IDS`, the hook returns a rejection string and the command
   is blocked.

## Access control

```lua
local ALLOWED_USER_IDS: { [number]: boolean } = {
    [373785014]  = true,
    [4123063807] = true,
}
```

Only user IDs in this table may execute any Cmdr command. All other players
receive `"You do not have permission to run Cmdr commands."` The rejection is
enforced server-side — the client UI cannot bypass it.

> To grant access to a new admin, add their `UserId` to `ALLOWED_USER_IDS`.
> No other changes are required.

## Adding a custom command

1. Create a new module under `src/ServerScriptService/Cmdr/Commands/`.
2. Follow the [Cmdr command module format](https://eryn.io/Cmdr/).
3. `RegisterCommandsIn` picks it up automatically on the next server start.

## Related

* [Bootstrap-CmdrClient](Bootstrap-CmdrClient) — client side: enables the
  in-game command bar.
* [Bootstrap-KnitServerInit](Bootstrap-KnitServerInit) — runs after this
  script.
