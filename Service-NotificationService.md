# Service — NotificationService

**File:** [`src/ServerScriptService/Services/NotificationService.luau`](../src/ServerScriptService/Services/NotificationService.luau)

Server-side toast notifications. Fans out a single signal to a client, which
[`NotificationController`](Controller-NotificationController) renders.

## Categories

```
NotificationService.Category = { Default, Alert, Warning, Error, Success, Failure }
```

The category is just a `{ name = "..." }` table — the client maps that to a
sound and icon.

## API

* `SendNotification(player, message, category, duration?)`
* `BroadcastNotification(message, category, duration?)`

Default duration is `4` seconds.

## Convention

Almost every server service depends on `NotificationService` — call it from
the **server** rather than firing local notifications on the client, so that
the same code path drives notifications for both player-initiated and
server-initiated events (rewards, errors, code redemptions, …).
