# Service — SeasonPassService

**File:** [`src/ServerScriptService/Services/SeasonPassService.luau`](../src/ServerScriptService/Services/SeasonPassService.luau)

Server-authoritative backend for the **30-tier Season Pass**.

## Persisted state

```
Profile.Data.SeasonPass = {
  Season_Tokens, Season_XP, Current_Tier,
  HasPremiumPass,
  Claimed_Free_Tiers     = { ["Tier_N"] = true, … },
  Claimed_Premium_Tiers  = { ["Tier_N"] = true, … },
}
```

Reconciliation runs on every load: `Current_Tier` is recomputed from
`Season_XP` via `SeasonPassConfig.ComputeTierFromXP` to defend against legacy
data and exploit attempts.

## Client RemoteFunctions

| Method | Purpose |
| --- | --- |
| `ClaimTierReward(tier, track)` | Track is `"Free"` or `"Premium"` (latter requires `HasPremiumPass`). Idempotent — re-claims rejected. |
| `SacrificeForXP(petIndex)` | Burns a unit from inventory, grants XP per `SeasonPassConfig`. |
| `SkipTierWithGems()` | Charges Gems from `Currencies` then advances tier. |
| `GetSeasonData()` | Returns a read-only snapshot. |

## Security guarantees

1. **Type validation** on every remote argument (`typeof` + range checks).
2. **Server-computed tier** — never trust the client.
3. **Atomic `DataService:Update`** for currency-spend → reward-grant pairs:
   gems are deducted *before* the reward is granted.
4. **Idempotent claim**: claim is rejected if `Claimed_*_Tiers[Tier_N]` is set.
5. **Per-action rate limit** of `0.5 s` (`RateLimits[player][action]`).
6. Premium pass purchase is granted **only** after profile is confirmed
   loaded inside `MarketplaceService.ProcessReceipt`.

## Client signal

* `SeasonDataUpdated` — fired after every mutation; the corresponding UI
  controller re-renders.

## Configuration

[`ReplicatedStorage.Modules.SeasonPassConfig`](../src/ReplicatedStorage/Modules/SeasonPassConfig.luau):

* `Tiers[N] = { XPRequired, Free = {…}, Premium = {…} }`
* `ComputeTierFromXP(xp) -> tier`
* `XPPerSacrifice` table.
