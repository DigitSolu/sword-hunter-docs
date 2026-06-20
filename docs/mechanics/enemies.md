# Enemy System

Five distinct enemy types exist in Sword Hunter, each with unique stats and behavior patterns. Enemies are spawned by the `EnemySpawner` and follow a finite state machine for AI behavior.

---

## Enemy Types

### Stats Table

| Type | HP | Speed (px/s) | Damage | Score | Role |
|:-----|:---|:-------------|:-------|:------|:-----|
| GRUNT | 20 | 80 | 8 | 10 | Standard melee unit (thugs) |
| SPEEDY | 12 | 180 | 5 | 15 | Fast flanker, low durability |
| TANK | 80 | 40 | 20 | 30 | Slow heavy hitter |
| BOMBER | 10 | 100 | 35 | 20 | Glass cannon, high burst |
| BOSS | 300 | 50 | 25 | 100 | Wave boss, massive HP pool |

### Original Game Context

In the original **Sword Hunter by Potato Play**, enemies are themed as:
- **Thugs** — Standard street-level enemies encountered in early chapters
- **Rival gang members** — Tougher variants found in mid-game stages
- **Elite variants** — Stronger versions of standard enemies with unique abilities
- **Bosses** — Powerful named enemies with unique mechanics (e.g., **"BOSS 7 - Robot MARK GANSO"**, fought in Chapter 7)

### Future Boss Mechanics

Based on the original game, bosses should have:
- **Unique attack patterns** — Different from standard enemy AI
- **Weak points** — Strategic targeting for bonus damage
- **Multiple phases** — Health-gated behavior changes
- **Special rewards** — Guaranteed sword/skill/gear drops on first clear

### Constants Definition

```gdscript
# constants.gd
const GRUNT_HP := 20.0
const GRUNT_SPEED := 80.0
const GRUNT_DAMAGE := 8.0
const GRUNT_SCORE := 10

const SPEEDY_HP := 12.0
const SPEEDY_SPEED := 180.0
const SPEEDY_DAMAGE := 5.0
const SPEEDY_SCORE := 15

const TANK_HP := 80.0
const TANK_SPEED := 40.0
const TANK_DAMAGE := 20.0
const TANK_SCORE := 30

const BOMBER_HP := 10.0
const BOMBER_SPEED := 100.0
const BOMBER_DAMAGE := 35.0
const BOMBER_SCORE := 20

const BOSS_HP := 300.0
const BOSS_SPEED := 50.0
const BOSS_DAMAGE := 25.0
const BOSS_SCORE := 100
```

---

## Enemy AI States

Every enemy uses a simple finite state machine with four states:

```
DESCENDING → APPROACHING → ATTACKING → DYING
```

### DESCENDING

The enemy spawns at `y = -100` (`Constants.ENEMY_SPAWN_Y`) and falls downward at 2× its normal move speed. It stops at a random Y position near the player's Y level (`PLAYER_Y - 200 ± 50`). The HP bar is hidden during descent.

```gdscript
State.DESCENDING:
    position.y += move_speed * delta * 2.0
    if position.y >= descent_target_y:
        state = State.APPROACHING
        hp_bar.visible = true
```

### APPROACHING

The enemy moves toward the player's X position while slowly descending. It tracks the player's current X coordinate each frame. Movement is clamped horizontally within screen bounds (30 to SCREEN_W - 30). The enemy stops descending at `PLAYER_Y - 120`.

```gdscript
State.APPROACHING:
    var player = _get_player()
    if player:
        var target_x = player.position.x
        var dx = target_x - position.x
        position.x += sign(dx) * move_speed * delta
        position.y += move_speed * 0.3 * delta
    else:
        position.y += move_speed * delta

    position.x = clamp(position.x, 30, Constants.SCREEN_W - 30)
    position.y = min(position.y, Constants.PLAYER_Y - 120)

    if player and position.distance_to(player.position) < 60.0:
        state = State.ATTACKING
        attack_timer.start(1.0)
```

### ATTACKING

The enemy stops moving and fires its `AttackTimer` at 1-second intervals. Each timeout calls `player.take_damage(damage_val)` and briefly flashes the enemy sprite yellow. The enemy remains in this state until killed.

```gdscript
State.ATTACKING:
    if attack_timer.is_stopped():
        attack_timer.start(1.0)

func _on_attack_timer_timeout():
    if state == State.ATTACKING:
        var player = _get_player()
        if player and player.has_method("take_damage"):
            player.take_damage(damage_val)
            sprite.modulate = Color.YELLOW
            await get_tree().create_timer(0.1).timeout
            if is_queued_for_deletion(): return
            sprite.modulate = Color.WHITE
```

### DYING

Triggered when HP reaches 0. The enemy:

1. Sets state to `DYING`
2. Awards score via `game_state.add_score(score_value)`
3. Emits `globals.enemy_killed.emit(enemy_type, position)`
4. Plays the death animation (12 frames, 8 FPS, non-looping)
5. Frees itself after the animation completes

```gdscript
func _die():
    state = State.DYING
    game_state.add_score(score_value)
    globals.enemy_killed.emit(enemy_type, position)

    sprite.play("death")
    await sprite.animation_finished
    queue_free()
```

---

## HP Bar

Each enemy has a `ProgressBar` (`$HPBar`) that:

- Is hidden during the DESCENDING state
- Becomes visible when entering APPROACHING state
- Is forced visible on taking damage (even if a one-shot kill)
- Updates its value to match current HP

```gdscript
func take_damage(amount: float):
    if state == State.DYING:
        return
    hp -= amount
    _hp_bar_update()
    hp_bar.visible = true
    # ...
```

---

## Animations

Every enemy uses an `AnimatedSprite2D` with runtime `SpriteFrames` loaded via `_setup_animations(character_type)`. The character type string maps to the asset folder:

| Enemy Type | Character Type | Asset Folder |
|---|---|---|
| GRUNT | `enemy_1` | `res://assets/characters/enemy_1/` |
| SPEEDY | `enemy_2` | `res://assets/characters/enemy_2/` |
| TANK | `enemy_3` | `res://assets/characters/enemy_3/` |
| BOMBER | `enemy_4` | `res://assets/characters/enemy_4/` |
| BOSS | `enemy_5` | `res://assets/characters/enemy_5/` |

Each character set has four animation slots built at runtime:

| Animation | Frames | FPS | Looping |
|---|---|---|---|
| `idle` | 2 | 5 | Yes |
| `walk` | 4 | 8 | Yes |
| `attack` | 4 | 12 | No |
| `death` | 12 | 8 | No |

```gdscript
func _setup_animations(char_name: String) -> void:
    var frames := SpriteFrames.new()

    frames.add_animation("idle")
    frames.set_animation_speed("idle", 5.0)
    frames.set_animation_loop("idle", true)
    frames.add_frame("idle", load("res://assets/characters/" + char_name + "/idle/idle_00.png"))
    frames.add_frame("idle", load("res://assets/characters/" + char_name + "/idle/idle_01.png"))
    # ... walk, attack, death follow the same pattern ...

    sprite.sprite_frames = frames
    sprite.play("idle")
```

---

## Stage Structure (Original Game)

In the original game, stages are organized into **Chapters** and **Stages**:

| Chapter | Stages | Description |
|:--------|:-------|:------------|
| Chapter 1 | 1-3 to 1-10+ | Introductory stages, basic thugs |
| Chapter 2-3 | Multiple stages | New enemy types, gear introduction |
| Chapter 4 | 1-10 | Mid-game difficulty spike |
| Chapter 5-6 | Multiple stages | Advanced enemies, skill combinations |
| Chapter 7+ | 1-20 | End-game content, bosses like "Robot MARK GANSO" |

### Wave Spawning

Wave composition changes as waves progress, governed by `enemy_spawner.gd:_spawn_enemy()`:

### Early Waves (1–2)

| Enemy | Probability |
|---|---|
| GRUNT | 80% |
| SPEEDY | 20% |

Primarily grunts with occasional speedy enemies.

### Mid Waves (3–5)

| Enemy | Probability |
|---|---|
| GRUNT | 40% |
| SPEEDY | 25% |
| TANK | 20% |
| BOMBER | 15% |

A balanced mix introducing tanks and bombers.

### Late Waves (6+)

| Enemy | Probability |
|---|---|
| GRUNT | 25% |
| SPEEDY | 20% |
| TANK | 20% |
| BOMBER | 20% |
| GRUNT (fallback) | 15% |

Full roster rotation with roughly equal distribution.

### Boss Waves

Every 5th wave, the **first enemy** spawned is a BOSS. All subsequent enemies in that wave follow the standard composition for the current wave tier.
