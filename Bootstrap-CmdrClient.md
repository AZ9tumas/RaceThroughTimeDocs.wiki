# Bootstrap — CmdrClient

**File:** [`src/StarterPlayer/StarterPlayerScripts/CmdrClient.client.luau`](../src/StarterPlayer/StarterPlayerScripts/CmdrClient.client.luau)

One-line client bootstrap that activates the **Cmdr** in-game command bar.

```lua
require(ReplicatedStorage:WaitForChild("CmdrClient"))
```

`CmdrClient` is the replicated client-side Cmdr module. Requiring it registers
the command bar and binds the default activation key (**F2** / developer
console) so that allowed users can type commands during play.

## Notes

* Access control is enforced entirely **server-side** by
  [CmdrBootstrap](Bootstrap-CmdrBootstrap)'s `"BeforeRun"` hook. This script
  does not check permissions — it just activates the UI for everyone. Players
  who are not in `ALLOWED_USER_IDS` will be rejected on execution, not on UI
  display.
* `WaitForChild("CmdrClient")` blocks until the `KnitServerInit` `StageUI`
  step has replicated the module to `ReplicatedStorage`.

## Related

* [Bootstrap-CmdrBootstrap](Bootstrap-CmdrBootstrap) — server-side command
  registration and access control.
