# Getting Started

This guide explains how to use vectorcade-shared in your project.

## Adding the Dependency

Add to your `Cargo.toml`:

```toml
[dependencies]
vectorcade-shared = "0.1"
```

For local development with the repository:

```toml
[dependencies]
vectorcade-shared = { path = "../vectorcade-shared/vectorcade-shared" }
```

## Basic Usage

### Implementing a Game

Games implement the `Game` trait:

```rust
use vectorcade_shared::{
    Game, GameCtx, GameMeta, DrawCmd, Stroke, Rgba
};
use glam::Vec2;

struct MyGame {
    player_pos: Vec2,
}

impl Game for MyGame {
    fn metadata(&self) -> GameMeta {
        GameMeta {
            name: "My Game",
            preferred_aspect: Some(4.0 / 3.0),
        }
    }

    fn reset(&mut self, _ctx: &mut GameCtx) {
        self.player_pos = Vec2::ZERO;
    }

    fn update(&mut self, ctx: &mut GameCtx, dt: f32) {
        // Read input and update game state
        use vectorcade_shared::input::Key;
        if ctx.input.key(Key::Left).is_down {
            self.player_pos.x -= 0.5 * dt;
        }
        if ctx.input.key(Key::Right).is_down {
            self.player_pos.x += 0.5 * dt;
        }
    }

    fn render(&mut self, _ctx: &mut GameCtx, out: &mut Vec<DrawCmd>) {
        // Clear screen
        out.push(DrawCmd::Clear { color: Rgba::BLACK });

        // Draw player as a simple shape
        let stroke = Stroke::new(Rgba::GREEN, 2.0);
        out.push(DrawCmd::Polyline {
            pts: vec![
                self.player_pos + Vec2::new(-0.05, -0.05),
                self.player_pos + Vec2::new(0.0, 0.05),
                self.player_pos + Vec2::new(0.05, -0.05),
            ],
            closed: true,
            stroke,
        });
    }
}
```

### Using the RNG

The `GameRng` trait provides deterministic random numbers:

```rust
use vectorcade_shared::{GameRng, GameRngExt, Xorshift64};

let mut rng = Xorshift64::new(12345);

// Random float in [0, 1)
let f = rng.next_f32();

// Random float in range
let x = rng.range_f32(-1.0, 1.0);

// Random integer in range
let i = rng.range_i32(0, 10);

// Random chance (50%)
if rng.chance(0.5) {
    // ...
}

// Pick random element
let items = ["red", "green", "blue"];
if let Some(color) = rng.pick(&items) {
    println!("Selected: {}", color);
}
```

### Collision Detection

Basic collision detection with AABB and Circle:

```rust
use vectorcade_shared::{Aabb, Circle, line_circle_intersect};
use glam::Vec2;

// AABB collision
let box1 = Aabb::from_center(Vec2::ZERO, Vec2::splat(0.5));
let box2 = Aabb::from_center(Vec2::new(0.3, 0.0), Vec2::splat(0.5));

if box1.overlaps(&box2) {
    // Collision!
}

// Circle collision
let circle = Circle::new(Vec2::ZERO, 0.1);
let bullet_start = Vec2::new(-1.0, 0.0);
let bullet_end = Vec2::new(1.0, 0.0);

if line_circle_intersect(bullet_start, bullet_end, &circle) {
    // Bullet hit the circle!
}
```

### Math Utilities

Common math operations:

```rust
use vectorcade_shared::{lerp, clamp, wrap_position, normalize_angle};
use glam::Vec2;
use std::f32::consts::PI;

// Linear interpolation
let mid = lerp(0.0, 100.0, 0.5); // 50.0

// Clamping
let clamped = clamp(150.0, 0.0, 100.0); // 100.0

// Screen wrapping (Asteroids-style)
let pos = Vec2::new(1.5, -0.2);
let wrapped = wrap_position(pos); // Vec2(-0.5, -0.2)

// Angle normalization
let angle = normalize_angle(3.0 * PI); // PI
```

## Display List Model

Games don't render directly. Instead, they produce a list of `DrawCmd` values that a renderer consumes:

```mermaid
sequenceDiagram
    participant Engine
    participant Game
    participant Renderer

    Engine->>Game: update(ctx, dt)
    Game->>Game: Update state
    Engine->>Game: render(ctx, out)
    Game->>Game: Push DrawCmds to out
    Engine->>Renderer: Process DrawCmds
    Renderer->>Renderer: Draw to screen
```

This separation allows:
- Different renderers (wgpu, WebGL, software)
- Recording/playback of frames
- Network synchronization

## See Also

- [[API-Reference]] - Complete API listing
- [[Modules]] - Detailed module docs
- [[Architecture]] - Design overview
