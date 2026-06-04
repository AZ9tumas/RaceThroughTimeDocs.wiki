# Module — SoundHandler

**File:** [`src/ReplicatedStorage/Modules/SoundHandler.luau`](../src/ReplicatedStorage/Modules/SoundHandler.luau)

Client-side sound playback utility. Provides a thin, fault-tolerant wrapper
around `SoundService` that avoids the `sound:Play()` / `sound:Stop()` boilerplate
and silently no-ops when a named sound is missing, keeping call sites clean.

## Usage

```lua
local SoundHandler = require(ReplicatedStorage.Modules.SoundHandler)

SoundHandler.Play("ThunderStrike")       -- plays the Sound if found
SoundHandler.Stop("DimensionCrackSound") -- stops it if found
```

## API

| Function | Description |
| --- | --- |
| `SoundHandler.Play(name)` | Finds the first `Sound` instance named `name` directly under `SoundService` and calls `:Play()`. Silent no-op if missing or wrong class. |
| `SoundHandler.Stop(name)` | Same lookup; calls `:Stop()`. |

## Sound lookup

Both functions use `SoundService:FindFirstChild(name)` and validate the class
with `instance:IsA("Sound")` before acting. No `warn` is emitted on failure,
so missing sounds are swallowed completely.

## Consumers

| Sound name | Caller |
| --- | --- |
| `"ThunderStrike"` | [`ThunderVFX`](Module-ThunderVFX) strike loop |
| `"MassiveThunderStrike"` | [`DimensionCrackVFX`](Module-DimensionCrackVFX) activation |
| `"Phase12"` | [`TrailCameraVFX`](Module-TrailCameraVFX) activation |
| `"TrackRunSound"` | [`TrackController`](Controller-TrackController) on run start |
| `"Egg Choir"`, `"Egg Sparkles"` | [`TutorialController`](Controller-TutorialController) celebration |

## Notes

* All sounds must be parented **directly to `SoundService`** (not to a folder
  inside it) for the lookup to succeed.
* This module is `require`-cached by each consumer at module scope; no
  significant overhead.

## Related

* [Module-ThunderVFX](Module-ThunderVFX)
* [Module-TrailCameraVFX](Module-TrailCameraVFX)
* [Module-DimensionCrackVFX](Module-DimensionCrackVFX)
