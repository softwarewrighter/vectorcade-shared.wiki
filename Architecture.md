# Architecture

This page describes the crate structure and design principles of vectorcade-shared.

## Design Principles

1. **Pure Rust** - No WASM bindings, no wgpu, no web-sys dependencies
2. **Platform Agnostic** - Compiles and runs anywhere Rust runs
3. **Minimal Dependencies** - Only `glam` for math (with `libm` for no-std)
4. **Trait-Based Abstraction** - Define interfaces, not implementations
5. **sw-checklist Compliance** - Max 7 modules per crate, max 7 functions per module

## Workspace Structure

The workspace contains three crates with clear responsibilities:

```mermaid
graph LR
    subgraph vectorcade-core
        RGBA[Rgba]
        RNG[GameRng]
        XOR[Xorshift64]
    end

    subgraph vectorcade-math
        COLL[Collision]
        HELP[Helpers]
        PROJ[Projection]
        TRANS[Transform]
    end

    subgraph vectorcade-shared
        GAME[Game trait]
        DRAW[DrawCmd]
        INPUT[InputState]
        FONT[VectorFont]
    end

    vectorcade-core --> vectorcade-shared
    vectorcade-math --> vectorcade-shared
```

## Crate Responsibilities

### vectorcade-core

Basic types with no external dependencies beyond `glam`:

| Module | Contents |
|--------|----------|
| `color` | `Rgba` color type with 10 preset colors |
| `rng` | `GameRng` trait, `Xorshift64` implementation |

### vectorcade-math

Math utilities and collision detection:

| Module | Contents |
|--------|----------|
| `collision` | `Aabb`, `Circle`, line intersection |
| `helpers` | `lerp`, `clamp`, `remap`, `wrap_position` |
| `projection` | 3D perspective projection, angle utilities |
| `transform` | 2D transformation matrices |

### vectorcade-shared

API contracts for games and renderers:

| Module | Contents |
|--------|----------|
| `draw` | `DrawCmd` enum, `Stroke`, `Line2` |
| `font` | `VectorFont` trait, `GlyphPath`, `FontStyleId` |
| `game` | `Game` trait, `GameCtx`, `ScreenInfo` |
| `input` | `InputState` trait, `Key`, `Axis`, `Button` |

## Module Dependency Graph

```mermaid
graph TD
    subgraph vectorcade-shared
        draw --> font
        game --> draw
        game --> input
    end

    subgraph vectorcade-core
        rng
        color
    end

    subgraph vectorcade-math
        collision
        helpers
        projection
        transform
    end

    draw --> color
    game --> rng
```

## File Structure

```
vectorcade-shared/           # Workspace root
+-- Cargo.toml               # Workspace manifest
+-- vectorcade-core/
|   +-- src/
|       +-- lib.rs
|       +-- color.rs
|       +-- rng/
|           +-- mod.rs
|           +-- ext.rs
|           +-- xorshift.rs
+-- vectorcade-math/
|   +-- src/
|       +-- lib.rs
|       +-- helpers.rs
|       +-- projection.rs
|       +-- transform.rs
|       +-- collision/
|           +-- mod.rs
|           +-- aabb.rs
|           +-- circle.rs
+-- vectorcade-shared/
    +-- src/
        +-- lib.rs
        +-- draw.rs
        +-- font.rs
        +-- input.rs
        +-- game/
            +-- mod.rs
            +-- ctx.rs
            +-- coords.rs
```

## Multi-Repo DAG

This workspace is the root of a larger multi-repo dependency graph:

```mermaid
graph TB
    SHARED[vectorcade-shared]
    FONTS[vectorcade-fonts]
    RENDER[vectorcade-render-wgpu]
    GAMES[vectorcade-games]
    WEB[vectorcade-web-yew]

    SHARED --> FONTS
    SHARED --> RENDER
    FONTS --> GAMES
    RENDER --> GAMES
    SHARED --> GAMES
    GAMES --> WEB
```

Each repository is developed independently and can be worked on in parallel by different teams or agents.

## See Also

- [[Home]] - Overview
- [[Modules]] - Detailed module documentation
- [[API-Reference]] - Public API summary
