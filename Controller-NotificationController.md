# Controller — NotificationController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/NotificationController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/NotificationController.luau)

Client toast renderer. Listens to
[`NotificationService.ShowNotification`](Service-NotificationService) and
exposes a local `ShowNotification` for client-only triggers.

## Categories

```
NotificationController.Category = {
  Default = { name, sound = nil,           icon = "ℹ️" },
  Alert   = { name, sound = "AlertSound",  icon = "🔔" },
  Warning = { name, sound = "WarningSound",icon = "⚠️" },
  Error   = { name, sound = "ErrorSound",  icon = "❌" },
  Success = { name, sound = "SuccessSound",icon = "✅" },
  Failure = { name, sound = "FailureSound",icon = "❌" },
}
```

The category drives both the toast colour band and the sound played from
`SoundService`.

## Render

A `TweenService` tween fades and slides each toast into the notification
stack; `Debris:AddItem` removes the toast after `DEFAULT_DURATION`. Multiple
toasts are stacked vertically.
