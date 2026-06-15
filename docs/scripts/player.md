# Player — `player.gd`

**File:** `res://scripts/player.gd`  
**Extends:** `CharacterBody2D`  
**Group:** `player`

The player character handles horizontal movement (keyboard + touch drag), area-based attacks with cooldown, damage/hit reactions, healing, death sequence, runtime animation setup, and stat updates.

## Scene Structure

| Node | Type | Purpose |
|:-----|:-----|:--------|
| `$AnimatedSprite` | `AnimatedSprite2D` | Player sprite with runtime `SpriteFrames` |
| `$CollisionShape2D` | `CollisionShape2D` | Player collision body |
| `$AttackArea` | `Area2D` | Attack detection zone |
| `$AttackArea/AttackShape` | `CollisionShape2D` | Rectangle shape for attack range |
| `$AnimatedSprite/SlashEffect` | `GPUParticles2D` | Visual slash particle effect |

## State Variables

| Variable | Type | Default | Description |
|:---------|:-----|:--------|:------------|
| `can_attack` | `bool` | `true` | Cooldown gate — prevents attack spam |
| `is_dead` | `bool` | `false` | Set to `true` when health reaches 0 |

## Movement System

Movement is processed in `_physics_process(delta)` and supports two input methods simultaneously.

### Keyboard Controls

| Action | Key | Effect |
|:-------|:----|:-------|
| `move_left` | A key | Move character left |
| `move_right` | D key | Move character right |

The `move_left` action also includes mouse button 1 and screen drag events for editor testing.

### Touch/Drag Controls

The `touch` action, which includes `InputEventScreenDrag` and `InputEventScreenTouch`, is checked in `_physics_process`. When the touch is active:

```gdscript
var touch_pos = get_global_mouse_position()
var diff = touch_pos.x - position.x
if abs(diff) > 10:
    move_dir.x = sign(diff)
```

The player moves horizontally toward the touch/mouse position with a 10-pixel dead zone to prevent jitter.

### Screen Bounds

The player's X position is clamped to the screen width minus half the collision shape width:

```gdscript
var half_width = collision.shape.get_rect().size.x * scale.x / 2
var min_x = half_width
var max_x = Constants.SCREEN_W - half_width
position.x = clamp(position.x, min_x, max_x)
```

The player's Y position is fixed (set by `main.gd` to `Constants.PLAYER_Y = 1600`).

### Facing Direction

The sprite is flipped horizontally to face the movement direction:

- `move_dir.x < 0` → `sprite.flip_h = true` (facing left)
- `move_dir.x > 0` → `sprite.flip_h = false` (facing right)

## Attack System

### Trigger

Attacks can be triggered in two ways, both handled in `_input(event)`:

1. **Keyboard:** `attack` action (Space key or mouse button 1).
2. **Touch:** Any `InputEventScreenTouch` with `pressed == true` (tap anywhere).

### `_try_attack()`

If `can_attack` is false (cooldown active), the function returns early. Otherwise:

1. Sets `can_attack = false`.
2. Plays the `attack` animation on the sprite.
3. Restarts and emits the `SlashEffect` particle system.
4. Checks `attack_area.has_overlapping_bodies()` for enemies.
5. For each overlapping body in the `enemy` group that has a `take_damage` method, calls `body.take_damage(game_state.player_attack_damage)`.
6. If the player has life steal (`player_life_steal > 0`), heals for `damage * life_steal`.
7. Waits for the attack cooldown timer (from `game_state.player_attack_cooldown`, default 0.4s), then sets `can_attack = true`.

### Attack Area Setup

`_setup_attack_area()` updates the attack range rectangle to match the player's current attack range stat from `game_state.player_attack_range`. This is called after upgrades that modify attack range.

## Damage and Hit Reactions

### `take_damage(amount: float)`

Called by enemies when they attack the player. If `is_dead`, returns early. Otherwise:

1. Subtracts `amount` from `game_state.player_current_hp`.
2. Emits `player_damaged` signal with the damage amount and remaining HP.
3. Flashes the sprite red for 0.1 seconds.
4. Triggers screen shake on the `Main` node (0.15s duration, 8.0 strength).
5. If HP drops to 0 or below, calls `_die()`.

### `heal_player(amount: float)`

Adds `amount` to `player_current_hp`, clamped to `player_max_hp`. Called by the life steal mechanic during attacks.

## Death Sequence

### `_die()`

1. Sets `is_dead = true` — this gates all input, physics, and damage processing.
2. Emits the `player_died` global signal (main.gd listens to this).
3. Plays the `death` animation (12 frames, 8 FPS, no loop).
4. Awaits `sprite.animation_finished`.
5. Waits an additional 0.5 seconds.
6. Calls `get_tree().call_group("game_manager", "_on_player_died")` — which triggers the game over sequence in `main.gd`.

## Animation Setup

### `_setup_animations()`

Called in `_ready()`. Builds a `SpriteFrames` resource at runtime and assigns it to `$AnimatedSprite`. No `AnimationPlayer` is used.

| Animation | Frames | FPS | Loop | Frame Files |
|:----------|:-------|:---|:-----|:------------|
| `idle` | 2 | 5 | Yes | `idle_00.png`, `idle_01.png` |
| `walk` | 4 | 8 | Yes | `walk_00.png` – `walk_03.png` |
| `attack` | 4 | 12 | No | `attack_00.png` – `attack_03.png` |
| `death` | 12 | 8 | No | `death_00.png` – `death_11.png` |

All frames are loaded from `res://assets/characters/player/{anim}/{anim}_XX.png`.

After building the frames, the sprite starts playing `idle`.

## Stat Updates

### `_update_stats()`

Called when stats change from upgrades. Currently a placeholder — stats are read directly from `game_state` autoload at runtime rather than being cached locally. Attack area and cooldown are the most dynamic values; the attack area is updated immediately via `_setup_attack_area()`, while the cooldown is read fresh from `game_state` each time `_try_attack()` runs.

### `_update_health_bar()`

Placeholder for updating a UI health bar through signals. The actual health display is managed by the UI layer via the `player_damaged` signal.

## Autoloads Referenced

| Reference | Key Properties Used |
|:----------|:-------------------|
| `/root/game_state` | `player_max_hp`, `player_current_hp`, `player_speed`, `player_attack_damage`, `player_attack_range`, `player_attack_cooldown`, `player_life_steal` |
| `/root/globals` | Signals: `player_damaged`, `player_died` |
| `/root/Main` | Method: `shake_screen()` |
