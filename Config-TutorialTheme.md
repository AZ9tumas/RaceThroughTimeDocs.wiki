# Config — TutorialTheme

**File:** [`src/ReplicatedStorage/Configs/TutorialTheme.luau`](../src/ReplicatedStorage/Configs/TutorialTheme.luau)

Visual identity configuration for the tutorial UI. Every colour, font, radius,
animation timing, and particle count used by
[`TutorialController`](Controller-TutorialController) is defined here so the
look can be retuned without touching any rendering code.

## Fonts

| Key | Value | Usage |
| --- | --- | --- |
| `FontHeader` | `Enum.Font.FredokaOne` | Message banner text — playful, rounded. |
| `FontBody` | `Enum.Font.GothamBold` | Counter pill and pointer arrows — matches existing RTT UI. |

## Panel (message banner)

The top-centre gradient message banner.

| Key | Type | Description |
| --- | --- | --- |
| `GradientTop` | `Color3` | Blue (`64, 132, 255`) — top colour of the gradient. |
| `GradientBottom` | `Color3` | Purple (`123, 78, 255`) — bottom colour. |
| `Stroke` | `Color3` | White border stroke. |
| `StrokeTransparency` | `number` | `0.15` — slightly transparent. |
| `Text` | `Color3` | White. |
| `TextStroke` | `Color3` | Dark navy (`20, 24, 60`) — shadow behind message text. |
| `CornerRadius` | `UDim` | `UDim.new(0, 18)` — large rounded corners. |

## Counter (progress pill)

The `"X / target"` pill that appears below the banner during orb/fuel steps.

| Key | Type | Description |
| --- | --- | --- |
| `GradientTop` | `Color3` | Yellow-gold (`255, 214, 84`). |
| `GradientBottom` | `Color3` | Orange (`255, 150, 40`). |
| `Text` | `Color3` | Dark brown (`40, 26, 0`) for contrast. |
| `Stroke` | `Color3` | White. |
| `CornerRadius` | `UDim` | `UDim.new(1, 0)` — fully circular pill. |

## Arrow (pointer)

The bobbing `▼`/`▲` glyph for both UI and world pointer modes.

| Key | Type | Description |
| --- | --- | --- |
| `Color` | `Color3` | Red (`255, 64, 72`) — high-visibility. |
| `Stroke` | `Color3` | White — ensures contrast on any background. |
| `BobStuds` | `number` | `2.0` — world billboard vertical travel distance. |
| `BobPixels` | `number` | `14` — UI arrow vertical travel distance. |
| `BobTime` | `number` | `0.6` s — one full bob cycle. |

## Beam (Step 6 — egg station guide)

The curved `Beam` connecting the player to the nearest egg stand.

| Key | Type | Description |
| --- | --- | --- |
| `FaceCamera` | `bool` | `true` — always visible from any angle. |
| `LightEmission` | `number` | `1` — fully emissive. |
| `LightInfluence` | `number` | `0` — not lit by scene lighting. |
| `Brightness` | `number` | `4` — intense glow. |
| `Segments` | `number` | `18` — smooth curve. |
| `Width0` / `Width1` | `number` | `0.8` / `0.45` studs — tapered width. |
| `CurveSize0` / `CurveSize1` | `number` | `1.5` / `-1.5` — gentle S-curve. |
| `Transparency` | `NumberSequence` | Slightly transparent near ends for soft fade. |
| `Color` | `ColorSequence` | Red→orange red gradient. |

## Confetti (Step 13 celebration)

| Key | Type | Description |
| --- | --- | --- |
| `Colors` | `{ Color3 }` | 5 bright accent colours (red, blue, yellow, green, purple). |
| `Count` | `number` | Number of pieces spawned in the burst. |

## Pop-in timing

| Key | Default | Description |
| --- | --- | --- |
| `PopInTime` | *(defined in theme)* | Seconds for the `UIScale` bounce-in tween on banner first-show (Back easing). |

## Related

* [Controller-TutorialController](Controller-TutorialController) — sole consumer; reads every key here.
* [Config-TutorialSteps](Config-TutorialSteps) — step definitions.
* [Config-TutorialConfig](Config-TutorialConfig) — numeric targets.
