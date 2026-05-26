# Controller — EnchantmentController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/EnchantmentController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/EnchantmentController.luau)

A **thin** wrapper over [`EnchantmentService`](Service-EnchantmentService).
Display logic is intentionally out of scope — this controller only exposes
two methods that an enchantment UI can call.

## Public methods

| Method | Returns | Purpose |
| --- | --- | --- |
| `GetOffers(worldName)` | `{ Offer }? \| nil` | Blocks (`:await()`) on the server's offer list for the given world. Returns `nil` if the world is not enchantable for this player or offers have not been generated yet. |
| `EnchantPet(petDetails, worldName, enchID)` | `(success: boolean, info: any)` | Sends the enchant request. `petDetails` must be a table containing a string `ID` (the runtime pet id assigned by [`PetService`](Service-PetService)). |

Each `Offer` looks like:

```lua
{ ID = 1, Type = "MoreGems", Percentage = 9, Equation = "75 * x + 30 * y + 150 * z" }
```

## Notes

* The controller intentionally does **not** send any pet stat or cost data
  to the server — the server fetches `petData.TierLevel` itself and computes
  the cost from the equation. Clients can only choose *which offer* and
  *which pet*.
* `OffersUpdated` is a server-side `Knit.Signal` — open enchantment UIs can
  subscribe directly via `Knit.GetService("EnchantmentService").OffersUpdated:Connect(...)`.

## Related

* [Service-EnchantmentService](Service-EnchantmentService)
* [Controller-PetModalUIController](Controller-PetModalUIController) — natural
  host for a future enchantment panel (when wired in).
