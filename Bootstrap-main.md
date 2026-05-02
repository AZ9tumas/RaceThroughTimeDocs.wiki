# Bootstrap — main (server loop)

**File:** [`src/ServerScriptService/main.luau`](../src/ServerScriptService/main.luau)

A function exported as `Main()` and invoked **after** `Knit.Start()` resolves
in [`KnitServerInit`](Bootstrap-KnitServerInit).

## What it does

For every player (existing + future):

1. Awaits `DataService:OnSessionReady(player)` — a Promise that resolves once
   the `ProfileStore` profile is loaded **and** any post-load reconciliation
   (pet IDs, season pass tier reconciliation, etc.) has completed.
2. Calls `StarService:Start(player)` to begin the star-spawn loop.

The function is intentionally tiny; per-domain start-up logic should live
inside the relevant service’s `KnitStart()` rather than be added here.

## Why a separate `Main`?

Some services (e.g. `StarService`) require **all other services** to be ready
before they begin per-player work. Putting that logic in a `KnitStart` would
race against other services. `main` runs after Knit has fully started, so all
`Knit.GetService(...)` lookups are safe.
