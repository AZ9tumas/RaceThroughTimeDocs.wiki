# Controller — StarController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/StarController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/StarController.luau)

Owns **client-side rendering and pickup** of stars. Server only sends spawn /
remove signals; this controller handles spawning the model, running proximity
checks, and playing the collection effect.

## Spawn / remove

* `StarService.SpawnStars(arrayOfSpawnInfo)` — bulk initial spawn.
* `StarService.SpawnStar(spawnInfo)` — trickle-spawn.
* `StarService.RemoveStar(starId)` / `RemoveAllStars()` — clean-up.

`SpawnedStars[id] = { Instance, Position, IsVIP? }` is the local registry.

## Proximity check loop

A single `RunService.RenderStepped` connection (`ProximityCheckConnection`)
walks `SpawnedStars` once per frame. When the local player’s `HumanoidRootPart`
is within the star’s pickup radius:

1. `CollectionDebounce[id] = true` to prevent double-fires.
2. Send `StarService:CollectStar(id)`.
3. Tween the star toward the player using
   [`StarAnimations.CreateCollectionTween`](../src/ReplicatedStorage/Modules/StarAnimations.luau)
   (`COLLECTION_EFFECT_DURATION = 0.25 s`).
4. On tween complete, `Destroy()` the instance.

`ActiveCollectionTweens[id]` records the tween + original size/transparency
so a `RemoveAllStars` mid-tween can cancel cleanly.

## Pet pickup integration

[`PetController`](Controller-PetController) reuses this proximity API so pet
collections route through the same debounce and tween — the only difference
is the source position (pet head instead of player root).
