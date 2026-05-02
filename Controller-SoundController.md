# Controller — SoundController

**File:** [`src/StarterPlayer/StarterPlayerScripts/Controllers/SoundController.luau`](../src/StarterPlayer/StarterPlayerScripts/Controllers/SoundController.luau)

Owns the **background music** loop and exposes a `PlaySFX(name)` helper used
across other controllers.

## Volume defaults

```
BACKGROUND_MUSIC_VOLUME = 0.3
SFX_VOLUME              = 0.5
```

## Settings integration

`Settings.MusicEnabled` / `SFXEnabled` mirror the `Profile.Meta.Settings`
flags. They’re refreshed when [`SettingsController`](Controller-SettingsController)
fires its toggle. When `MusicEnabled` flips off, `BackgroundMusic.Volume = 0`
(rather than `Pause`) so re-enabling restores immediately.

## API

* `PlaySFX(name)` — finds a sound under `ReplicatedStorage.Assets.Sounds.<name>`,
  clones it onto `SoundService`, plays once, and `Debris`-cleans it.
* `PlayMusic(name)` / `StopMusic()` — explicit overrides if a scene needs a
  different music track.
