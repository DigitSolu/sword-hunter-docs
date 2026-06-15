# Enemy Spawner — `enemy_spawner.gd`

**File:** `res://scripts/enemy_spawner.gd`  
**Extends:** `Node`

Handles wave spawning logic — timing, enemy type selection, spawn positioning, and wave completion tracking. Attached as a child of the `Main` scene.

## State Variables

| Variable | Type | Default | Description |
|:---------|:-----|:--------|:------------|
| `spawn_timer` | `Timer` | (created in `_ready`) | Repeating timer that triggers enemy spawns |
| `wave_active` | `bool` | `false` | Whether a wave is currently in progress |
| `enemies_spawned` | `int` | `0` | Count of enemies spawned so far in the current wave |
| `enemies_to_spawn` | `int` | `0` | Total enemies to spawn in the current wave |
| `spawn_interval` | `float` | `0.8` | Delay (seconds) between spawns |

## Timer Setup

In `_ready()`, a `Timer` node is created programmatically (not placed in the scene):

```gdscript
spawn_timer = Timer.new()
spawn_timer.one_shot = false
spawn_timer.timeout.connect(_on_spawn_timer)
add_child(spawn_timer)
```

The timer is a free-running, repeating timer. It is started in `start_wave()` and stopped when all enemies have been spawned or when `stop_spawning()` is called.

## Wave Spawning Flow

### `start_wave(wave_number: int)`

Called by `main.gd` when a new wave begins. This function:

1. Sets `wave_active = true`.
2. Resets `enemies_spawned` to 0.
3. Calculates the total enemy count for this wave.
4. Calculates the spawn interval: `max(0.3, 0.8 - wave * 0.02)` — gets faster as waves progress, capped at 0.3s minimum.
5. Updates `game_state.enemies_in_wave` and resets `game_state.enemies_killed_in_wave` to 0.
6. Connects the `enemy_killed` signal from `/root/globals` to `_on_enemy_killed` (with `CONNECT_ONE_SHOT` to avoid duplicate connections on repeated waves).
7. Starts the spawn timer.

### `_on_spawn_timer()`

Called each time the spawn timer fires. If all enemies for the wave have been spawned (`enemies_spawned >= enemies_to_spawn`), the timer is stopped. Otherwise, `_spawn_enemy()` is called and `enemies_spawned` is incremented.

## Enemy Type Selection Algorithm

### `_spawn_enemy()`

The enemy type is determined by the current wave and a random roll.

#### Boss Wave Check

If the wave number is a multiple of `Constants.BOSS_WAVE_INTERVAL` (5) and this is the first enemy of the wave, a `BOSS` is spawned.

#### Early Waves (wave < 3)

| Roll Range | Enemy Type |
|:-----------|:-----------|
| 0.0 – 0.79 | `GRUNT` (majority) |
| 0.8 – 1.0 | `SPEEDY` |

#### Medium Waves (wave 3–5)

| Roll Range | Enemy Type |
|:-----------|:-----------|
| 0.0 – 0.39 | `GRUNT` |
| 0.4 – 0.64 | `SPEEDY` |
| 0.65 – 0.84 | `TANK` |
| 0.85 – 1.0 | `BOMBER` |

#### Late Waves (wave >= 6)

| Roll Range | Enemy Type |
|:-----------|:-----------|
| 0.0 – 0.24 | `GRUNT` |
| 0.25 – 0.44 | `SPEEDY` |
| 0.45 – 0.64 | `TANK` |
| 0.65 – 0.84 | `BOMBER` |
| 0.85 – 1.0 | `GRUNT` (fallback, boss handled above) |

#### Character Type Mapping

The enemy type is mapped to a sprite character string:

| `EnemyType` | Character Sprite String |
|:------------|:------------------------|
| `GRUNT` | `enemy_1` |
| `SPEEDY` | `enemy_2` |
| `TANK` | `enemy_3` |
| `BOMBER` | `enemy_4` |
| `BOSS` | `enemy_5` |

### Spawn Position

X position is randomized: `randf_range(50, Constants.SCREEN_W - 50)` — anywhere between 50px from the left and 50px from the right edge.

Y position is fixed: `Constants.ENEMY_SPAWN_Y` (-100) — above the visible screen.

### Enemy Instantiation

The enemy scene (`res://scenes/enemy.tscn`) is preloaded and instantiated. The `enemy_type` and `character_type` properties are set on the instance before adding it as a child of the spawner node.

```gdscript
var enemy_scene = preload("res://scenes/enemy.tscn")
var enemy = enemy_scene.instantiate()
enemy.position = Vector2(spawn_x, Constants.ENEMY_SPAWN_Y)
enemy.enemy_type = enemy_type
enemy.character_type = character_type
add_child(enemy)
```

## Wave Completion Tracking

### `_on_enemy_killed(_enemy_type, _position)`

Connected to the `enemy_killed` global signal. Each time an enemy dies:

1. `game_state.enemies_killed_in_wave` is incremented by 1.
2. If the count meets or exceeds `enemies_to_spawn`, the wave is complete:
   - `wave_active` is set to `false`.
   - The `wave_cleared` signal is emitted with the current wave number.

This triggers `main.gd`'s `_on_wave_cleared()` handler.

### `stop_spawning()`

Stops the spawn timer and sets `wave_active = false`. Called by `main.gd` when the player dies to prevent further enemy spawns.

## Constants Referenced

| Constant | Value | Purpose |
|:---------|:------|:--------|
| `Constants.WAVE_BASE_ENEMIES` | 5 | Base enemy count for wave 1 |
| `Constants.WAVE_ENEMY_INCREMENT` | 2 | Enemies added per wave |
| `Constants.BOSS_WAVE_INTERVAL` | 5 | Boss fight every N waves |
| `Constants.SCREEN_W` | 1080 | Viewport width for spawn X bounds |
| `Constants.ENEMY_SPAWN_Y` | -100 | Y position above screen where enemies spawn |
| `Constants.EnemyType` | (enum) | All 5 enemy type enum values |
