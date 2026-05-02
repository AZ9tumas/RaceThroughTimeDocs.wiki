# Service — BossService

**File:** [`src/ServerScriptService/Services/BossService.luau`](../src/ServerScriptService/Services/BossService.luau)

Manages a **single global boss** that rotates through `Stats.Bosses`. The
boss model is cloned into every world’s `SpawnLocation` so all players see it
no matter which world they are in.

## Lifecycle

1. `SpawnBoss()` — picks the next boss key in `Stats.Bosses`, despawns the
   previous clones, anchors and disables collision on the new ones, places
   them on each world’s `SpawnLocation`.
2. Players damage the boss while in [BossFight] state (set by
   [`MainBossController`](Controller-MainBossController)).
3. When the boss’s health reaches zero, `BossService` distributes rewards
   based on `LastPlayerDamageTime` participation and calls `SpawnBoss` again.

## Internal state

* `CurrentBossIndex`, `CurrentBossKey` — current rotation marker.
* `SpawnedBosses` — array of cloned models across all worlds.
* `LastPlayerDamageTime[player]` — used for reward eligibility.

## Helpers

* `AnchorAndDisableCollision(model)` — applied to every clone so the boss is
  decorative and only damageable through the controller’s damage requests.

## Related

* [Controller-MainBossController](Controller-MainBossController) — drives
  the boss UI bar, summon button, and damage loop.
