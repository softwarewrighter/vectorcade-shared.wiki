# Modules

Detailed documentation for each module in the workspace.

## vectorcade-core

### color

RGBA color type for vector graphics.

```mermaid
classDiagram
    class Rgba {
        +f32 r
        +f32 g
        +f32 b
        +f32 a
        +rgb(r, g, b) Rgba
        +with_a(a) Rgba
        +lerp(other, t) Rgba
    }
```

**Color Constants:**

| Constant | RGB Values | Use Case |
|----------|------------|----------|
| `BLACK` | (0, 0, 0) | Background |
| `WHITE` | (1, 1, 1) | Primary UI |
| `GREEN` | (0, 1, 0) | Classic vector |
| `PHOSPHOR` | (0.2, 1, 0.2) | Authentic CRT |
| `RED` | (1, 0, 0) | Enemies/danger |
| `BLUE` | (0, 0, 1) | Player/friendly |
| `YELLOW` | (1, 1, 0) | Highlights |
| `CYAN` | (0, 1, 1) | Effects |
| `MAGENTA` | (1, 0, 1) | Special |
| `ORANGE` | (1, 0.5, 0) | Warnings |

### rng

Deterministic random number generation for games.

```mermaid
classDiagram
    class GameRng {
        <<trait>>
        +next_u32() u32
        +next_u64() u64
        +next_f32() f32
        +range_f32(lo, hi) f32
        +range_i32(lo, hi) i32
        +chance(p) bool
        +pick_index(len) Option~usize~
    }

    class GameRngExt {
        <<trait>>
        +pick(slice) Option~T~
    }

    class Xorshift64 {
        -u64 state
        +new(seed) Xorshift64
        +default_seed() Xorshift64
    }

    GameRng <|-- Xorshift64
    GameRng <|-- GameRngExt
```

**Why deterministic RNG?**
- Replay support (same seed = same game)
- Network synchronization
- Testing and debugging

## vectorcade-math

### collision

2D collision detection primitives.

```mermaid
classDiagram
    class Aabb {
        +Vec2 min
        +Vec2 max
        +from_center(center, half) Aabb
        +from_min_max(min, max) Aabb
        +center() Vec2
        +half_extents() Vec2
        +contains_point(p) bool
        +overlaps(other) bool
    }

    class Circle {
        +Vec2 center
        +f32 radius
        +new(center, radius) Circle
        +contains_point(p) bool
        +overlaps_circle(other) bool
        +overlaps_aabb(aabb) bool
    }
```

**Collision Functions:**

| Function | Tests | Algorithm |
|----------|-------|-----------|
| `line_aabb_intersect` | Line vs AABB | Slab method |
| `line_circle_intersect` | Line vs Circle | Quadratic formula |

### helpers

General math helper functions.

| Function | Description | Use Case |
|----------|-------------|----------|
| `lerp(a, b, t)` | Linear interpolation | Animation, easing |
| `inv_lerp(a, b, v)` | Inverse lerp | Finding t value |
| `remap(v, ...)` | Range remapping | Unit conversion |
| `clamp(x, lo, hi)` | Clamp to range | Bounds limiting |
| `wrap_signed_unit(x)` | Wrap to [-1, 1) | Screen coords |
| `wrap_range(x, lo, hi)` | Wrap to range | Custom bounds |
| `wrap_position(p)` | Wrap Vec2 | Asteroids-style |

### projection

3D projection and angle utilities for 2.5D games like Battlezone and Tempest.

```mermaid
flowchart LR
    P3D[3D Point] --> PROJ[project_persp]
    PROJ --> P2D[2D Point]
    PROJ --> NONE[None if behind camera]

    L3D[3D Line] --> LPROJ[project_line_3d]
    LPROJ --> L2D[2D Line]
    LPROJ --> CLIP[Clipped if crossing near plane]

    ROT[Point + Angle] --> ROTY[rotate_point_y]
    ROTY --> ROTP[Rotated Point]
```

| Function | Description |
|----------|-------------|
| `project_persp` | 3D to 2D perspective projection |
| `project_line_3d` | Project 3D line with near-plane clipping |
| `rotate_point_y` | Rotate point around Y axis (tank/camera turning) |
| `depth_intensity` | Distance-based intensity falloff |
| `normalize_angle` | Normalize to [-PI, PI) |
| `angle_diff` | Shortest angular distance |

### transform

2D transformation matrices for use with `DrawCmd::PushTransform`.

| Function | Creates | Use |
|----------|---------|-----|
| `rot2(theta)` | Rotation matrix | Spinning objects |
| `translate2(t)` | Translation matrix | Moving objects |
| `scale2(s)` | Non-uniform scale | Stretching |
| `scale2_uniform(s)` | Uniform scale | Zooming |

## vectorcade-shared

### draw

Display-list rendering primitives.

```mermaid
flowchart TD
    subgraph DrawCmd
        CLEAR[Clear]
        LINE[Line]
        POLY[Polyline]
        TEXT[Text]
        PUSH[PushTransform]
        POP[PopTransform]
        BEGIN[BeginLayer]
        END[EndLayer]
    end

    GAME[Game.render] --> |pushes| DrawCmd
    DrawCmd --> |consumed by| RENDERER[Renderer]
```

**DrawCmd Variants:**

| Variant | Purpose | Fields |
|---------|---------|--------|
| `Clear` | Fill screen | `color` |
| `Line` | Single line | `Line2` |
| `Polyline` | Connected lines | `pts`, `closed`, `stroke` |
| `Text` | Vector text | `pos`, `text`, `size_px`, `color`, `style` |
| `PushTransform` | Push matrix | `Mat3` |
| `PopTransform` | Pop matrix | - |
| `BeginLayer` | Start group | `name` |
| `EndLayer` | End group | - |

### font

Vector font traits and types.

```mermaid
classDiagram
    class VectorFont {
        <<trait>>
        +style_id() FontStyleId
        +has_glyph(ch) bool
        +glyph_paths(ch) Vec~GlyphPath~
        +advance(ch) f32
    }

    class GlyphPath {
        +Vec~GlyphPathCmd~ cmds
    }

    class GlyphPathCmd {
        <<enum>>
        MoveTo(Vec2)
        LineTo(Vec2)
        Close
    }

    class FontStyleId {
        +u32 id
        +DEFAULT
        +ATARI
        +CINEMATRONICS
        +MIDWAY
        +VECTOR_SCANLINE
    }

    VectorFont --> GlyphPath
    GlyphPath --> GlyphPathCmd
    VectorFont --> FontStyleId
```

### game

Game lifecycle traits and context.

```mermaid
sequenceDiagram
    participant E as Engine
    participant G as Game
    participant R as Renderer

    E->>G: metadata()
    E->>G: reset(ctx)

    loop Every Frame
        E->>G: update(ctx, dt)
        E->>G: render(ctx, out)
        E->>R: process(out)
    end
```

**Key Types:**

| Type | Purpose |
|------|---------|
| `Game` | Trait for game implementations |
| `GameCtx` | Context with input, audio, RNG, screen |
| `GameMeta` | Game name and preferred aspect ratio |
| `ScreenInfo` | Display dimensions and DPI |
| `AudioOut` | Audio output trait (stub) |
| `Assets` | Asset loading trait (stub) |

### projectile

Projectile systems for 2D and 3D shooter games.

```mermaid
flowchart TD
    subgraph Projectile3D
        P3D[Create] --> U3D[Update]
        U3D --> |alive| U3D
        U3D --> |max_dist exceeded| DEAD3D[Dead]
        U3D --> HIT3D[hits_sphere]
    end

    subgraph Projectile2D
        P2D[Create] --> U2D[Update]
        U2D --> |alive| U2D
        U2D --> |lifetime expired| DEAD2D[Dead]
        U2D --> HIT2D[hits_circle]
    end
```

| Type | Use Case | Movement | Despawn |
|------|----------|----------|---------|
| `Projectile3D` | Battlezone, Tempest | Direction + speed | Max distance |
| `Projectile2D` | Asteroids | Velocity | Lifetime |

### input

Input abstraction layer.

```mermaid
flowchart LR
    KB[Keyboard] --> IS[InputState]
    GP[Gamepad] --> IS
    TOUCH[Touch] --> IS

    IS --> KEY[key]
    IS --> AXIS[axis]
    IS --> PTR[pointer]
```

**Input Types:**

| Type | Purpose |
|------|---------|
| `InputState` | Trait for input backends |
| `Key` | Keyboard keys enum |
| `Axis` | Virtual axes enum |
| `Button` | Button state (down, went_down, went_up) |
| `Pointer` | Mouse/touch position and state |

## See Also

- [[API-Reference]] - Quick reference
- [[Architecture]] - Design overview
- [[Getting-Started]] - Usage examples
