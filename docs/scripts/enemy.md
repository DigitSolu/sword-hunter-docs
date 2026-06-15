# Enemy — `enemy.gd`

**File:** `res://scripts/enemy.gd`  
**Extends:** `CharacterBody2D`  
**Group:** `enemy`

The enemy script implements a simple state machine with four states, per-type stat initialization from constants, runtime SpriteFrames animation setup, damage/death handling, and an attack timer.

## Scene Structure

| Node | Type | Purpose |
|:-----|:-----|:--------|
| `$AnimatedSprite` | `AnimatedSprite2D` | Enemy sprite with runtime `SpriteFrames` |
| `$CollisionShape2D` | `CollisionShape2D` | Enemy collision body |
| `$HPBar` | `ProgressBar` | Health bar shown when damaged |
| `$AttackTimer` | `Timer` | Timer for periodic attacks while in ATTACKING state |

## State Machine

The enemy uses a GDScript `enum State` with four values:

```
DESCENDING ──► APPROACHING ──► ATTACKING ──► DYING
                              (loops attack timer)
```

State transitions are driven by position checks in `_physics_process(delta)`.

### `DESCENDING`

The enemy spawns above the screen (Y = `-100`) and descends rapidly at 2x its movement speed until it reaches a target Y position:

```gdscript
descent_target_y = Constants.PLAYER_Y - 200.0 + randf_range(-50, 50)
```

This creates variation in where enemies stop descending, making formations feel organic. The descent target is set in `_ready()`.

**Transition:** When `position.y >= descent_target_y`, switches to `APPROACHING` and makes the HP bar visible.

### `APPROACHING`

The enemy moves toward the player's X position while continuing to descend slowly (at 30% of movement speed). The enemy is clamped to stay within `[30, SCREEN_W - 30]` on X and above `PLAYER_Y - 120` on Y.

**Transition:** When the enemy's distance to the player is less than 60.0 pixels, switches to `ATTACKING` and starts the attack timer (1.0-second interval).

### `ATTACKING`

The enemy stops horizontal/vertical movement and periodically attacks the player via the `AttackTimer`. If the timer is stopped for any reason it is restarted.

**Transition:** The only exit from `ATTACKING` is death (HP reaches 0).

### `DYING`

The enemy's velocity is set to zero. The death animation plays. After the animation finishes, the node is freed from the scene tree.

## Per-Type Stat Initialization

In `_ready()`, a `match` block on `enemy_type` sets the enemy's stats to the appropriate constants:

| `EnemyType` | Character Sprite | HP | Speed | Damage | Score |
|:------------|:-----------------|:---|:------|:-------|:------|
| `GRUNT` | `enemy_1` | 20 | 80 | 8 | 10 |
| `SPEEDY` | `enemy_2` | 12 | 180 | 5 | 15 |
| `TANK` | `enemy_3` | 80 | 40 | 20 | 30 |
| `BOMBER` | `enemy_4` | 10 | 100 | 35 | 20 |
| `BOSS` | `enemy_5` | 300 | 50 | 25 | 100 |

The `max_hp` and `hp_bar.max_value` are set from the resolved HP value. The HP bar starts invisible — it only appears when the enemy takes damage or reaches the `APPROACHING` state.

The `enemy_type` and `character_type` variables are set by the spawner before the enemy is added to the scene tree.

## Animation Setup

### `_setup_animations(char_name: String)`

Called in `_ready()` with the enemy's `character_type` string (e.g., `"enemy_1"`, `"enemy_5"`). Builds a `SpriteFrames` resource at runtime identical in structure to the player's animation setup.

| Animation | Frames | FPS | Loop | Pattern |
|:----------|:-------|:---|:-----|:--------|
| `idle` | 2 | 5 | Yes | `{char_name}/idle/idle_00.png` – `idle_01.png` |
| `walk` | 4 | 8 | Yes | `{char_name}/walk/walk_00.png` – `walk_03.png` |
| `attack` | 4 | 12 | No | `{char_name}/attack/attack_00.png` – `attack_03.png` |
| `death` | 12 | 8 | No | `{char_name}/death/death_00.png` – `death_11.png` |

Frame resources are loaded via:

```gdscript
load("res://assets/characters/" + char_name + "/idle/idle_00.png")
```

After building frames, the sprite starts playing `idle`.

## Damage and Death Handling

### `take_damage(amount: float)`

Called by the player's attack system when an enemy is within the attack area. If the enemy is already in `DYING` state, the call is ignored. Otherwise:

1. Subtracts `amount` from `hp`.
2. Updates the HP bar.
3. Makes the HP bar visible (on first damage).
4. Performs a brief flash effect: sprite modulation is set to `Color.WHITE` (no visible change since that's the default — the brief 0.05s pause still creates a subtle stutter reaction).
5. If `hp <= 0`, calls `_die()`.

### `_die()`

1. Sets `state = State.DYING`.
2. Adds `score_value` to the game score via `game_state.add_score()`.
3. Emits `enemy_killed` global signal with the enemy type and position.
4. Plays the `death` animation.
5. Awaits `sprite.animation_finished`.
6. Calls `queue_free()` to remove the node from the scene.

## Attack Timer Logic

### `_on_attack_timer_timeout()`

Connected in `_ready()` to the `AttackTimer`'s `timeout` signal. If the enemy is in `ATTACKING` state:

1. Gets a reference to the player via `_get_player()`.
2. If the player exists and has a `take_damage` method, calls `player.take_damage(damage_val)`.
3. Flashes the enemy sprite yellow for 0.1 seconds.
4. Resets sprite modulation back to white.

The `_get_player()` helper searches for nodes in the `player` group and returns the first result (or `null` if no player exists).

## Autoloads and References

| Reference | Purpose |
|:----------|:--------|
| `/root/game_state` | Score tracking via `add_score()` |
| `/root/globals` | Emits `enemy_killed` signal |
| `Constants.EnemyType` | Enum for all 5 enemy types |
| `Constants.*_HP`, `Constants.*_SPEED`, etc. | Per-enemy-type stat constants |
