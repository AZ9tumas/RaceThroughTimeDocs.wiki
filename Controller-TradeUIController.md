# Controller — TradeUIController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/TradeUIController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/TradeUIController.luau)

Renders the trade UI: the **player list**, the **trade main screen**, and the
**incoming-request popup**. All server interaction goes through
[`TradeController`](Controller-TradeController).

## Frames

```
PlayerGui.NewUI.Frames.TradePlayerList
  Frame    -- container
    Close
    ScrollingFrame  -- one row per other player
      Row
        Headshot
        Username
        UIStroke   -- yellow when selected
        Trade      -- "Trade" button

PlayerGui.NewUI.Frames.TradeMain
  Frame
    OurOffer / TheirOffer (pet slots)
    LockIn, Accept, Cancel
    Status (text, "Waiting for X...")
```

## Stroke colours

```
STROKE_COLOR_DEFAULT  = (5, 16, 43)
STROKE_COLOR_SELECTED = (255, 240, 0)
```

## Headshots

`SafeGetHeadshot(userId)` is wrapped in `pcall` so a thumbnail-API outage
silently falls back to `rbxasset://textures/ui/GuiImagePlaceholder.png`.

## Subscriptions

* `TradeController.OnTradeStarted` — open the main screen.
* `TradeController.OnOfferUpdated` — re-render slots.
* `TradeController.OnLockedIn` / `OnAccepted` — flip button states.
* `TradeController.OnCompleted` — flash the received pets and close.
