# Service — PetService

**File:** [`src/ServerScriptService/Services/PetService.luau`](../src/ServerScriptService/Services/PetService.luau)

Owns the **pet inventory, equipping, spawning, and despawning** pipeline.
Pet **motion** is handled client-side; the server only ensures the model exists
in workspace under the right ownership and that star pickup requests are valid.

## Data model

```lua
type Pet = {
  Name, PetType, Multiplier,
  PickupRangeBonus?, RoamRange?, StarCollectionRadius?, Velocity?,
  World?, Level?, TierLevel?, TierName?, Rarity?,
  ID?, Equipped?, Locked?,
}
```

Pets live as rows in `Profile.Data.Inventory.PetInventory`. `EquippedPets`
holds **inventory indices** (max 3 by default; raised by the `ExtraPets`
gamepass).

`ID`s are **runtime-only** GUIDs regenerated each session and tracked in
`PlayerPetIDs` so client requests can refer to pets by stable id without
serialising into the profile.

## Client signals

| Signal | When fired |
| --- | --- |
| `PetEquipped` | After `EquipPet` succeeds |
| `PetUnequipped` | After `UnequipPet` succeeds |

## Public methods

* `EquipPet(player, petIndex)` / `UnequipPet(player, petIndex)`
* `DeletePet(player, petIndex)` — refuses if pet is locked.
* `LockPet(player, petIndex, locked)`
* `MergePets(player, tierLevel, selectedIDs)` — uses `PetMergeStats` to compute
  the merged result; consumes the source pets.
* `SpawnPet(player, petIndex)` / `DespawnPet(player, petIndex)` — places the
  pet model under workspace with the player set as owner, using a dedicated
  collision group.
* `SpawnAllEquippedPets(player)` — invoked by `DataService` after profile load.

## Pet model storage

Models live in `ServerStorage.Assets.PetModels.<PetType>` and are cloned at
spawn time. The collision group `Pets` is created at first spawn so pets do
not collide with players or each other.

## Related

* [Controller-PetController](Controller-PetController) — drives positions,
  facing, and star-collection per render step.
* [Service-StarService](Service-StarService) — receives the validated pickup
  requests and credits stars.
* [Service-RebirthService](Service-RebirthService) — may wipe `PetInventory`
  when `KeepPets = false`.
