# Controller — PetModalUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/PetModalUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/PetModalUIController.luau)

Owns the **pet detail modal** and the **merge picker**. The modal is opened
from the inventory grid; the merge picker is launched from inside the modal.

## Pet detail modal

Renders a single pet’s name / icon / rarity / multiplier on a dark overlay.
Action buttons (Equip, Lock, Delete, Merge) forward into
[`InventoryUIController`](Controller-InventoryUIController) /
[`PetService`](Service-PetService).

## Merge picker

The merge UI lets the player select copies of the same pet to combine into a
higher tier. Logic lives mostly inside the controller because the math —
`required copies`, `tier upgrade`, `next tier multiplier` — is computed
locally from
[`PetMergeStats`](../src/ReplicatedStorage/Modules/PetMergeStats.luau).

```
type MergeState = {
  TierLevel?, RequiredCopies, SelectedCount, …
}
```

`UpdateMergeUI(tierLevel, petType, world)` is called by `InitUI` (server
push) and after local selection changes. When `SelectedCount ==
RequiredCopies` the **Confirm** button submits the selected pet IDs to
`PetService:MergePets`.

## Missing copies dev product

If the player is missing copies, an upsell button prompts the
`MissingMerge_*` dev product. On a successful receipt, the server resumes the
merge using `PendingMergeData` (see
[`PetService`](Service-PetService)).
