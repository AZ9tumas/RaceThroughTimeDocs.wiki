# Service — RedeemCodeService

**File:** [`src/ServerScriptService/Services/RedeemCodeService.luau`](../src/ServerScriptService/Services/RedeemCodeService.luau)

Promo-code redemption. Codes are defined as plain Lua tables next to the
service so adding a code is a one-table edit and they live in source control.

## Adding a code

```lua
RedeemCodeService.Codes.MYCODE = {
    Name = "MYCODE",
    OnTrigger = function(player)
        local DataService = Knit.GetService("DataService")
        DataService:Update(player, "Currencies", function(c)
            c.Cash = (c.Cash or 0) + 1500000
            return c
        end)
        DataService:FireDataReady(player)
    end,
}
```

## Persistence

Redeemed codes are stored in `Profile.Data.Meta.RedeemedCodes[code] = true`
and the `RedeemCode` remote refuses re-redemption.

## API

* `RedeemCode(player, code) -> (success, errorMessage?)`
* `Client:RedeemCode(code)` — exposed remote.
