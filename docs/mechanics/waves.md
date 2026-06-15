# Wave System

Waves are the core game progression mechanic. Each wave presents a group of enemies that must be eliminated before the player can advance. The wave system is managed by `EnemySpawner` and tracked by the `GameState` singleton.

---

## Wave Formula

The number of enemies per wave is calculated as:

```
enemy_count = WAVE_BASE_ENEMIES + (wave_number - 1) × WAVE_ENEMY_INCREMENT
```

| Constant | Value |
|---|---|
| `WAVE_BASE_ENEMIES` | 5 |
| `WAVE_ENEMY_INCREMENT` | 2 |
| `BOSS_WAVE_INTERVAL` | 5 |

```gdscript
func _calculate_enemy_count(wave: int) -> int:
    var base = Constants.WAVE_BASE_ENEMIES
    var increment = Constants.WAVE_ENEMY_INCREMENT
    return base + (wave - 1) * increment
```

---

## Spawn Interval

Enemies spawn one at a time using a repeating `Timer`. The interval between spawns decreases as waves progress:

```
spawn_interval = max(0.3, 0.8 - wave_number * 0.02)
```

| Wave | Spawn Interval |
|---|---|
| 1 | 0.80 s |
| 2 | 0.78 s |
| 3 | 0.76 s |
| 4 | 0.74 s |
| 5 | 0.72 s |
| 10 | 0.62 s |
| 15 | 0.52 s |
| 20 | 0.42 s |
| 25 | 0.30 s (min) |
| 26+ | 0.30 s (clamped) |

The interval is clamped to a minimum of 0.3 seconds so enemy spawns never exceed that frequency.

---

## Wave Lifecycle

### Starting a Wave

`Main.gd:start_next_wave()` increments `game_state.current_wave` by 1, emits the `wave_started` signal, waits 0.5 seconds, then calls `spawner.start_wave()`.

```gdscript
func start_next_wave():
    game_state.current_wave += 1
    var wave = game_state.current_wave

    globals.wave_started.emit(wave)
    await get_tree().create_timer(0.5).timeout
    spawner.start_wave(wave)
```

### During a Wave

The `EnemySpawner` runs its spawn timer. Each tick spawns one enemy at a random X position (`randf_range(50, SCREEN_W - 50)`) at `y = -100`. The spawner tracks:

- `enemies_spawned` — how many have been created
- `enemies_to_spawn` — total for the wave (from `_calculate_enemy_count`)
- `enemies_killed_in_wave` — tracked in `game_state`

```gdscript
func start_wave(wave_number: int):
    wave_active = true
    enemies_spawned = 0
    enemies_to_spawn = _calculate_enemy_count(wave_number)
    spawn_interval = max(0.3, 0.8 - wave_number * 0.02)
    game_state.enemies_in_wave = enemies_to_spawn
    game_state.enemies_killed_in_wave = 0

    globals.enemy_killed.connect(_on_enemy_killed, CONNECT_ONE_SHOT)
    spawn_timer.start(spawn_interval)
```

### Clearing a Wave

When an enemy dies, `EnemySpawner._on_enemy_killed()` increments `game_state.enemies_killed_in_wave`. Once that count reaches `enemies_to_spawn`:

1. `wave_active` is set to `false`
2. The `wave_cleared` signal is emitted
3. After a 0.3s celebration delay, the upgrade menu is shown

```gdscript
func _on_enemy_killed(_enemy_type, _position):
    game_state.enemies_killed_in_wave += 1

    if game_state.enemies_killed_in_wave >= enemies_to_spawn:
        wave_active = false
        globals.wave_cleared.emit(game_state.current_wave)
```

```gdscript
# main.gd
func _on_wave_cleared(wave_number: int):
    await get_tree().create_timer(0.3).timeout
    upgrade_menu.show_upgrades()
```

---

## Wave Difficulty Scaling

| Wave | Enemies | Spawn Interval | Boss? | Composition |
|---|---|---|---|---|
| 1 | 5 | 0.80 s | No | 80% Grunt, 20% Speedy |
| 2 | 7 | 0.78 s | No | 80% Grunt, 20% Speedy |
| 3 | 9 | 0.76 s | No | 40% Grunt, 25% Speedy, 20% Tank, 15% Bomber |
| 4 | 11 | 0.74 s | No | 40% Grunt, 25% Speedy, 20% Tank, 15% Bomber |
| 5 | 13 | 0.72 s | **Yes** | Boss first, then mid-wave mix |
| 6 | 15 | 0.70 s | No | 25% Grunt, 20% Speedy, 20% Tank, 20% Bomber, 15% Grunt |
| 7 | 17 | 0.68 s | No | Late-wave full mix |
| 8 | 19 | 0.66 s | No | Late-wave full mix |
| 9 | 21 | 0.64 s | No | Late-wave full mix |
| 10 | 23 | 0.62 s | **Yes** | Boss first, then late-wave mix |

---

## Wave Tracking

All wave state is stored in `game_state.gd`:

```gdscript
# game_state.gd
var current_wave := 0
var enemies_in_wave := 0
var enemies_killed_in_wave := 0
```

The game does **not** automatically track a "max wave reached" — the player continues until they die, with waves scaling indefinitely.

---

## Between-Wave Flow

```
Wave cleared
    → 0.3s delay
    → Upgrade menu shown (game paused)
    → Player picks an upgrade
    → Game unpaused
    → Call to main.start_next_wave()
    → current_wave += 1
    → 0.5s delay
    → Next wave begins spawning
```
