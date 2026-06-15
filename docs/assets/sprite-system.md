# Sprite System — AnimatedSprite2D + Runtime SpriteFrames

Sword Hunter uses an **AnimatedSprite2D** with **runtime-constructed SpriteFrames** for all character animation. There is no `AnimationPlayer` involved in frame-based animation — the animation timeline is driven entirely by the `SpriteFrames` resource.

## Architecture

```
AnimatedSprite2D
    └── sprite_frames: SpriteFrames  (built at runtime in _ready())
            ├── animation "idle"   — 2 frames, 5 FPS, loop
            ├── animation "walk"   — 4 frames, 8 FPS, loop
            ├── animation "attack" — 4 frames, 12 FPS, no loop
            └── animation "death"  — 12 frames, 8 FPS, no loop
```

Each character (player and 5 enemy types) follows this identical structure. The `SpriteFrames` resource is built fresh every time a character node enters the scene — it is not pre-imported or stored in a resource file.

## How Frames Are Loaded at Runtime

In `_ready()`, both `player.gd` and `enemy.gd` call a `_setup_animations()` method that:

1. Creates a new `SpriteFrames` instance.
2. Adds each animation with `frames.add_animation(name)`.
3. Sets speed and loop mode.
4. Loads each frame image with `load("res://assets/characters/{name}/{anim}/{anim}_XX.png")`.
5. Assigns the `SpriteFrames` to `$AnimatedSprite.sprite_frames`.
6. Calls `sprite.play("idle")`.

For the player (`player.gd`), the character name is hardcoded as `"player"`:

```gdscript
frames.add_frame("idle", load("res://assets/characters/player/idle/idle_00.png"))
```

For enemies (`enemy.gd`), the character name is a parameter (`character_type`) set by the spawner:

```gdscript
frames.add_frame("idle", load("res://assets/characters/" + char_name + "/idle/idle_00.png"))
```

## Why Runtime SpriteFrames Instead of AnimationPlayer

The runtime approach was chosen for the following reasons:

### 1. No Import Bottleneck

SpriteFrames can be configured entirely in code without requiring any import settings, `.import` files, or resource preloading. Every character follows the same four-animation template, so a single code path generates all animations consistently.

### 2. Consistent Template Across All Characters

All six characters (player + 5 enemies) share the exact same animation structure — same frame counts, same FPS values, same loop settings. Writing this once in code is simpler and more maintainable than creating 6 separate `AnimationPlayer` nodes or 6 `.tres` resource files.

### 3. Easier Character Additions

Adding a new enemy type requires only placing sprite frames in the correct folder path and adding one enum entry + one branch in the spawner. No animation resources, blend trees, or state machine nodes need to be created in the editor.

### 4. No AnimationPlayer Overhead

`AnimationPlayer` in Godot 4 is designed for complex tweening, property tracks, and blended animations. For simple frame-swapping (play these PNGs at this rate), `AnimatedSprite2D + SpriteFrames` is the correct, lightweight tool. Using `AnimationPlayer` to drive frame animation would require adding sprite frame tracks manually for every character — adding no benefit over `SpriteFrames`.

### 5. Stateless Design

Since `SpriteFrames` is constructed fresh in `_ready()`, there are no external resource dependencies. The `.tscn` file for each character node does not need to reference any specific `.tres` file — the frames are loaded from image paths at runtime. This means the same enemy scene works for all 5 enemy types just by changing the `character_type` string.

## When Would AnimationPlayer Be Preferable?

`AnimationPlayer` would be a better choice if the project needed:

- Blended animation transitions (crossfade between idle and walk)
- Property animation alongside frame changes (bobbing, scaling, color cycling)
- Complex state machine transitions (Godot 4 `AnimationTree`)
- Pre-baked cutscenes or scripted sequences

Sword Hunter has none of these requirements — characters have discrete, non-blended animations that swap instantly based on state. `AnimatedSprite2D` + runtime `SpriteFrames` is the simpler, faster approach for this use case.
