# Controller — MainBossController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/MainBossController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/MainBossController.luau)

Drives the **single global boss UI** — health bar, summon button, and the
client-side damage loop while the player is in a boss fight.

## UI references

`PlayerGui.NewUI.TopBar.ServerBar` hosts the boss progress bar
(`Unlockfill`) and the `bossTitle` label. The summon button is a separate
optional element used by the gamepass flow.

## Loops

| Loop | Purpose |
| --- | --- |
| `healthConnection` | Reads boss health from server (via `BossService`) and tweens `Unlockfill.Size` toward `(progress, 0, 1, 0)`. |
| `bossFightConnection` | Active only while the player is in a boss fight; drives the active visuals. |
| `playerDamageLoop` | While the player is in range and the boss is alive, sends a damage tick to the server every interval. |

Each connection is stored in module-locals and disconnected on
`PlayerRemoving` / boss death to avoid leaks.

## Color states

* `COLOR_HEALTH_ACTIVE = (46, 204, 113)` — green while alive.
* `COLOR_INACTIVE = (255, 100, 50)` — orange when boss is despawning.
