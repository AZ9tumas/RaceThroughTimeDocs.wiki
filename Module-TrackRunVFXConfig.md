# Module — TrackRunVFXConfig

**File:** [`src/ReplicatedStorage/Modules/TrackRunVFXConfig.luau`](../src/ReplicatedStorage/Modules/TrackRunVFXConfig.luau)

Single source of truth for every numeric parameter used by the track-run VFX
system. Shared by both the server (`TrackVFXService`) and client (`VFXObjects`,
`TrailCameraVFX`, `ThunderVFX`).

---

## VFX activation thresholds

Each entry is a `VFXEntry` table that tells the handler **when** to promote
the effect from the queue to active.

```luau
export type VFXEntry = {
    Enabled:          boolean,
    ThresholdMode:    "AbsoluteDistance" | "PercentageOfTotal" | "Both",
    AbsoluteDistance: number,
    PercentageOfTotal:number,
    MinPercentage:    number?,  -- optional guard on projectedRunDistance/playerBest
}
```

| Entry | `PercentageOfTotal` | `MinPercentage` | Notes |
| --- | --- | --- | --- |
| `Ninja` | 0% | — | Activates immediately (always-on de facto). |
| `RunningDust` | 0% | — | Activates immediately. |
| `AfterImages` | 0% | — | Activates immediately. |
| `Aura` | 0% | — | Activates immediately. |
| `Trail` | 15% | 30% | Requires run to be ≥ 30% of player's best. |
| `Thunder` | 15% | 30% | Same guard as Trail. |
| `DimensionCrack` | 55% | 75% | Only fires if run is ≥ 75% of player's best. |

`MinPercentage` guards prevent high-end effects from appearing for players
whose all-time best distance is too short to give the effect meaningful
screen time.

---

## Trail length growth

| Key | Default | Description |
| --- | --- | --- |
| `TrailBaseLifetime` | `0.1` s | Starting `Trail.Lifetime` on application. |
| `TrailMaxLifetime` | `0.35` s | Cap (trail never grows beyond this). |
| `TrailGrowthRate` | `0.05` s/s | Increase per second of run time. |

---

## In-run camera offset (tangent chase view)

| Key | Default | Description |
| --- | --- | --- |
| `TrackCameraHeight` | `5` studs | Above TrackChar HRP centre. |
| `TrackCameraBack` | `10` studs | Behind HRP along `+Z` local space. |
| `TrackCameraEntryBlendPeriod` | `0.35` s | Cubic ease-out blend from the default Custom camera pose into the arena tangent view on run start. |

---

## Trail cinematic camera phases

All values in seconds; see [`TrailCameraVFX`](Module-TrailCameraVFX) for the
full phase descriptions.

| Key | Default | Phase |
| --- | --- | --- |
| `TrailCameraInitialTurnPeriod` | `0.25` s | 1 — Hold position; rotate to face runner |
| `TrailCameraReverseToCenterPeriod` | `0.5` s | 2 — Dolly backward to arena centre |
| `TrailCameraFaceDownPeriod` | `0.25` s | 3 — Rotate to look straight down |
| `TrailCameraAscendPeriod` | `0.5` s | 4 — Rise straight up |
| `TrailCameraAscendDistance` | `110` studs | Total height gain in phase 4 |
| `TrailCameraReturnPeriod` | `0.35` s | 5 — Return to chase pose (pre-DC) |

---

## Continuous camera shake (Trail-owned)

The shake starts when `Trail` activates and ramps in intensity with
`DistanceTraveled` up to `TrailShakeRampDistance` (saturating at
`TrailShakeMaxMultiplier`).

| Key | Default | Description |
| --- | --- | --- |
| `TrackRunContinuousShakeMagnitude` | `0.04` studs | Base positional sway. |
| `TrackRunContinuousShakeRotation` | `0.05` deg | Base rotational sway. |
| `TrackRunContinuousShakeFrequency` | `3` Hz | Base oscillation rate. |
| `TrailShakeRampDistance` | `10,000,000` studs | Distance over which shake ramps to max. |
| `TrailShakeMaxMultiplier` | `4.0×` | Maximum shake intensity multiplier. |

`GetContinuousRunShakeCFrame(t, intensity)` is a pure function returning the
shake offset `CFrame` at time `t` and intensity `intensity`.

---

## DimensionCrack parameters

| Key | Default | Description |
| --- | --- | --- |
| `DimensionCrackBlackFadeDuration` | `1.5` s | Entry black-screen fade. |
| `DimensionCrackBlackFadeDurationOnEnd` | `2` s | Exit black-screen fade (end of run). |
| `DimensionCrackPreShakeDuration` | `0.5` s | Pre-crack camera shake. |
| `DimensionCrackPreShakeMagnitude` | `1.5` studs | Pre-crack positional magnitude. |
| `DimensionCrackPreShakeRotation` | `3.0` deg | Pre-crack rotational magnitude. |
| `DimensionCrackLightShakeMagnitude` | `0.08` studs | Ongoing DC camera shake. |
| `DimensionCrackLightShakeRotation` | `0.2` deg | Ongoing DC rotational shake. |
| `DimensionCrackLightShakeFrequency` | `2.5` Hz | Ongoing DC shake frequency. |
| `DimensionCrackLapBoostMultiplier` | `2.0×` | Particle speed boost on lap. |
| `DimensionCrackLapBoostDuration` | `0.35` s | Duration of lap boost. |
| `DimensionCrackShakeMaxMultiplier` | `4.0×` | Max shake ramp for DC camera. |
| `DimensionCrackShootingRate` | `30` p/s/emitter | Shooting circle emission rate. |
| `DimensionCrackStarsRate` | `5` p/s/emitter | Stars emission rate (post world-unlock). |
| `DimensionCrackShootingEmission` | `{"ShootingCircle"}` | Emitter names receiving the shooting rate. |

---

## Thunder parameters

### `ThunderStrike` (regular strike loop)

| Key | Description |
| --- | --- |
| `Interval` | Seconds between strikes. |
| `OriginHeight` | Studs above target where the bolt starts. |
| `BoltThickness` | Cylinder diameter (studs). |
| `BoltColor` | Pure white. |
| `BoltMaterial` | `Neon`. |
| `BranchCount` | Secondary branch forks per bolt. |
| `SubdivisionIterations` | Midpoint-displacement passes. |
| `InitialDisplacement` | Fraction of segment length for first offset. |
| `DisplacementFalloff` | Multiplier applied to max offset per pass. |
| `BranchLengthRatio` | Branch length as fraction of remaining main-bolt distance. |
| `BranchThicknessScale` | Branch diameter as fraction of main thickness. |
| `BoltLifetime` | Seconds fully visible. |
| `BoltFadeTime` | Seconds to fade out. |
| `FlashIntensity` | 0–1 screen-flash brightness. |
| `FlashFadeTime` | Screen-flash fade duration. |

### `ThunderMassiveStrike` (pre-crack single bolt)

Same keys as `ThunderStrike` but larger/more dramatic values, plus:

| Key | Description |
| --- | --- |
| `OriginHeight` | Much higher than normal. |
| `PreCrackDelay` | Seconds to wait after the bolt before activating the DC camera. |
| `Opts` | Full override table merged into `CreateThunder(opts)`. |

### `ThunderFog`

| Key | Description |
| --- | --- |
| `FogStartMin/Max` | Lerp range for `Lighting.FogStart`. |
| `FogEndMin/Max` | Lerp range for `Lighting.FogEnd`. |
| `FogColor` | Storm fog `Color3`. |
| `TweenDuration` | Seconds for the fog tween. |

### `ThunderCloudy`

| Key | Description |
| --- | --- |
| `AssetsFolderName` | Name of the `ReplicatedStorage` folder whose children are cloned into `Lighting`. |

---

## Related

* [Module-VFXObjects](Module-VFXObjects) — uses `IsThresholdMet`.
* [Module-ThunderVFX](Module-ThunderVFX) — reads `ThunderStrike`, `ThunderFog`, `ThunderCloudy`.
* [Module-TrailCameraVFX](Module-TrailCameraVFX) — reads phase durations and shake params.
* [Module-DimensionCrackVFX](Module-DimensionCrackVFX) — reads DC config and `ThunderMassiveStrike`.
* [Controller-TrackController](Controller-TrackController) — reads camera offsets and entry-blend period.
* [Service-TrackVFXService](Service-TrackVFXService) — reads `TrailBaseLifetime`, `TrailMaxLifetime`, `TrailGrowthRate`.
