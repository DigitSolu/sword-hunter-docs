# Animations — Frame Counts, FPS, Loop Settings, and Runtime Construction

All character animations in Sword Hunter are driven by `SpriteFrames` resources built at runtime in GDScript. There is no `AnimationPlayer` or pre-authored `.tres` animation resource — every animation is defined identically across all characters by the same code path.

## Animation Table

Every character (player + 5 enemy types) has exactly 4 animations with these properties:

| Animation | Frame Count | FPS | Looping | Visual Purpose |
|:----------|:-----------|:---|:--------|:---------------|
| `idle` | 2 | 5 | Yes | Breathing/standing pose while idle |
| `walk` | 4 | 8 | Yes | Movement along the X axis |
| `attack` | 4 | 12 | No | Swing/slash animation, plays once |
| `death` | 12 | 8 | No | Death sequence, plays once, then node is freed |

### Why These FPS Values

- **Idle (5 FPS):** A slow, subtle movement suggesting the character is alive but at rest. Two frames at this speed creates a gentle bob.
- **Walk (8 FPS):** Moderate pace suitable for frame-by-frame footstep motion. Four frames at 8 FPS completes one full cycle in 0.5 seconds.
- **Attack (12 FPS):** Faster rate for a snappy swing. Four frames at 12 FPS completes in ~0.33 seconds, which matches the base attack cooldown of 0.4 seconds.
- **Death (8 FPS):** Moderate speed for a dramatic collapse. Twelve frames at 8 FPS takes 1.5 seconds to complete, giving time for a visible death sequence.

### Why No Looping on Attack and Death

Attack plays once per swing and must not restart until the next swing. Playing it on loop would cause the attack visual to repeat while the cooldown is active. Death plays once and is followed by `queue_free()` — looping would cause the dead character to animate forever.

## How SpriteFrames Are Built at Runtime

Both `player.gd` and `enemy.gd` contain an identical `_setup_animations()` method pattern. The implementation in each script is nearly identical; only the character name string differs.

### Player (`player.gd`)

```gdscript
func _setup_animations() -> void:
    var frames := SpriteFrames.new()

    frames.add_animation("idle")
    frames.set_animation_speed("idle", 5.0)
    frames.set_animation_loop("idle", true)
    frames.add_frame("idle", load("res://assets/characters/player/idle/idle_00.png"))
    frames.add_frame("idle", load("res://assets/characters/player/idle/idle_01.png"))

    frames.add_animation("walk")
    frames.set_animation_speed("walk", 8.0)
    frames.set_animation_loop("walk", true)
    frames.add_frame("walk", load("res://assets/characters/player/walk/walk_00.png"))
    # ... walk_01.png through walk_03.png

    frames.add_animation("attack")
    frames.set_animation_speed("attack", 12.0)
    frames.set_animation_loop("attack", false)
    # ... attack_00.png through attack_03.png

    frames.add_animation("death")
    frames.set_animation_speed("death", 8.0)
    frames.set_animation_loop("death", false)
    # ... death_00.png through death_11.png

    sprite.sprite_frames = frames
    sprite.play("idle")
```

### Enemy (`enemy.gd`)

The enemy version is identical except frames are loaded via string concatenation:

```gdscript
func _setup_animations(char_name: String) -> void:
    var frames := SpriteFrames.new()
    frames.add_animation("idle")
    frames.set_animation_speed("idle", 5.0)
    frames.set_animation_loop("idle", true)
    frames.add_frame("idle", load("res://assets/characters/" + char_name + "/idle/idle_00.png"))
    frames.add_frame("idle", load("res://assets/characters/" + char_name + "/idle/idle_01.png"))
    # ... same pattern for walk, attack, death
    sprite.sprite_frames = frames
    sprite.play("idle")
```

The `char_name` parameter is set by the spawner (`enemy_spawner.gd`) from the `character_type` property and comes from the mapping:

| `EnemyType` | `char_name` |
|:------------|:------------|
| `GRUNT` | `"enemy_1"` |
| `SPEEDY` | `"enemy_2"` |
| `TANK` | `"enemy_3"` |
| `BOMBER` | `"enemy_4"` |
| `BOSS` | `"enemy_5"` |

## Frame Loading Path Pattern

All frames use the Godot `res://` path system:

```
res://assets/characters/{character_name}/{animation_name}/{animation_name}_{NN}.png
```

Where:
- `{character_name}` = `player`, `enemy_1`, `enemy_2`, `enemy_3`, `enemy_4`, or `enemy_5`
- `{animation_name}` = `idle`, `walk`, `attack`, or `death`
- `{NN}` = zero-padded frame index (00, 01, 02, ...)

## Animation Transitions at Runtime

Animations are switched via direct calls to `sprite.play(name)` in response to state changes:

| Context | Trigger | Animation Played |
|:--------|:--------|:-----------------|
| Player idle | Default at start, or after attack completes | `"idle"` |
| Player movement | `_physics_process` when `move_dir != Vector2.ZERO` | `"walk"` |
| Player attack | `_try_attack()` on input | `"attack"` |
| Player death | `_die()` when HP reaches 0 | `"death"` |
| Enemy idle | Default at start, and in DESCENDING state | `"idle"` |
| Enemy approach | Set in `_physics_process` but uses `"idle"` currently | `"idle"` |
| Enemy attack | `_on_attack_timer_timeout` — sprite modulation used instead | `"idle"` |
| Enemy death | `_die()` when HP reaches 0 | `"death"` |

Currently, the enemy state machine does not switch animations per state (it stays on `"idle"` during descending and approaching). The `_setup_animations` function includes all four animations, so adding state-driven animation switching in the future requires only adding `sprite.play("walk")` in the appropriate state branch.
