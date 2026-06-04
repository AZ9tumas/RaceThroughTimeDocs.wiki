# Module — VFXObjects (VFXHandler)

**File:** [`src/ReplicatedStorage/Modules/VFXObjects/init.luau`](../src/ReplicatedStorage/Modules/VFXObjects/init.luau)

The **parent handler** that owns every track-run VFX object. Acts as the
registry, lifecycle manager, and inter-object communication bus. Required by
[`TrackController`](Controller-TrackController) as `VFXHandler`.

## Architecture

Each VFX effect is an independent module in the `VFXObjects/` folder that
implements the `VFXObject` interface (defined in `types.luau`). The handler
manages them uniformly:

```
VFXHandler._registry  -- ordered list, informational only
VFXHandler._queue     -- pending objects not yet activated
VFXHandler._active    -- currently active objects ticked every frame
```

Objects can address siblings through the handler reference injected at
registration: `vfx.Handler.Trail`, `vfx.Handler.DimensionCrack`, etc.

## Registered objects (activation order)

| Field | Module | `AlwaysOn` | Threshold |
| --- | --- | --- | --- |
| `NinjaAnimation` | `NinjaAnimationVFX` | ✓ | — |
| `RunningDust` | `RunningDustVFX` | ✓ | — |
| `AfterImages` | `AfterImagesVFX` | ✓ | — |
| `Aura` | `AuraVFX` | — | `TrackRunVFXConfig.Aura` |
| `Trail` | `TrailVFX` | — | `TrackRunVFXConfig.Trail` |
| `Thunder` | `ThunderVFX` | — | `TrackRunVFXConfig.Thunder` |
| `DimensionCrack` | `DimensionCrackVFX` | — | `TrackRunVFXConfig.DimensionCrack` |

`AlwaysOn` objects are activated immediately in `Init`; threshold-gated objects
enter `_queue` and are promoted in `Update` when `IsThresholdMet` returns true.

## Lifecycle

### `VFXHandler:Init(context)`

Called once at run start. Resets `_queue`, `_active`, `_activations`.
Activates all `AlwaysOn` objects immediately. Queues the rest.

### `VFXHandler:Update(context)`

Called every `RenderStepped` frame (from `TrackController`'s
`BindToRenderStep` callback). Two passes:

1. **Tick active** — calls `:Update(context)` on every active object.
2. **Drain queue** — iterates in reverse; for each queued object checks
   `TrackRunVFXConfig.IsThresholdMet(entry, context)`. On first crossing,
   calls `:Activate(context)`, moves to `_active`, records activation
   telemetry in `_activations`.

### `VFXHandler:Deactivate(finalContext)`

Called when the run ends (normal, cancel, or force-stop). Calls
`:Deactivate(finalContext)` on all active objects, empties both lists, and
calls `_PrintAnalysis` to log activation distances and percentages for tuning.

### `VFXHandler:Retire(vfx)`

Moves a specific object from `_active` back to idle (neither queued nor
active). Used by siblings that ask each other to deactivate
(e.g. `DimensionCrackVFX` retires `ThunderVFX`).

## VFXObject interface (`types.luau`)

```luau
export type VFXObject = {
    Name:          string,
    Configuration: VFXEntry?,   -- nil = AlwaysOn
    Enabled:       boolean,
    AlwaysOn:      boolean?,
    Handler:       any,         -- back-reference set by VFXHandler

    IsActive:   (self) -> boolean,
    Activate:   (self, context: VFXContext) -> (),
    Deactivate: (self, ...any) -> (),
    Update:     (self, context: VFXContext) -> (),
}
```

## VFXContext type

```luau
export type VFXContext = {
    trackChar:           Model?,
    trackCharHRP:        BasePart?,
    trackCenter:         Vector3,
    trackData:           TrackData,
    distanceTraveled:    number,
    elapsedTime:         number,
    projectedRunDistance:number,
    dt:                  number,
    decelerating:        boolean?,
    decelerationAlpha:   number?,
    still:               boolean?,
}
```

## Related

* [Controller-TrackController](Controller-TrackController) — sole consumer; calls `Init`, `Update`, `Deactivate`.
* [Module-TrackRunVFXConfig](Module-TrackRunVFXConfig) — threshold definitions and `IsThresholdMet`.
* [Module-DimensionCrackVFX](Module-DimensionCrackVFX)
* [Module-ThunderVFX](Module-ThunderVFX)
* [Module-TrailCameraVFX](Module-TrailCameraVFX)
