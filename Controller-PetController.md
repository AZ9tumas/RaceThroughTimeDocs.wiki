# Controller — PetController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/PetController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/PetController.luau)

Runs the **client-side pet AI** for *every* player in the same world as the
local player. The server only spawns the pet model — motion, facing, and star
collection happen here.

## Behaviour

For every player in the same world:

* Pets follow their owner in formation, separated by `PET_FOLLOW_DISTANCE = 8`.
* Pets face the same direction as the owner.

For the **local** player only, when in arena (and not on the track / boss
fight):

* Each pet picks a nearby star (within `StarCollectionRadius` from
  `PetData`) and moves toward it.
* On reaching the star, the controller forwards a collection request to
  [`StarService`](Service-StarService) — server-side validation gates whether
  it actually counts.

## Heartbeat budget

The render-step loop is throttled with two timers:

* `ARENA_CHECK_INTERVAL = 0.2 s` — re-evaluate `IsInArena` based on player
  position.
* `PET_REFRESH_INTERVAL = 1.0 s` — re-resolve the per-player pet object map
  (handles equip/unequip without per-frame allocation).

`HideOtherPets` is sourced from
[`SettingsController`](Controller-SettingsController) (`HidePets`); when true,
non-local players’ pet models are simply not driven and their visibility is
hidden.

## Track / boss override

`IsOnTrack` and `IsBossFight` flags suppress the star-targeting branch so pets
don’t try to collect during these states.
