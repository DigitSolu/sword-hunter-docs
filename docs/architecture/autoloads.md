# AutoLoad Singletons

Sword Hunter uses two AutoLoad singletons registered in `project.godot`. Both extend `Node` and are loaded before any scene, making them globally accessible via their node paths.

## Registration

Defined in `project.godot` under the `[autoload]` section:

```
[autoload]
globals="*res://scripts/globals.gd"
game_state="*res://scripts/game_state.gd"
```

The `*` prefix marks them as **AutoLoad singletons** (not regular nodes), meaning they are:
- Loaded automatically when the project starts.
- Accessible via `$"/root/globals"` and `$"/root/game_state"` from any script.
- Persistent across scene changes (never freed).
- Executed before any other scene's `_ready()`.

---

## 1. globals.gd — Signal Bus

**File:** `scripts/globals.gd`

### Purpose

A dedicated **signal bus** — a lightweight singleton whose sole responsibility is declaring and emitting global signals. It has no methods or state variables; it is purely an `extends Node` with signal declarations.

### Access Pattern

```gdscript
# From any node in any scene:
$"/root/globals".wave_started.emit(1)
$"/root/globals".player_damaged.connect(_on_player_damaged)
```

### Why a Signal Bus?

- Decouples senders from receivers — no node needs a direct reference to another.
- Signals survive scene transitions because the singleton persists.
- All game-wide events flow through one observable point, making the communication graph easy to trace.

---

## 2. game_state.gd — State Manager

**File:** `scripts/game_state.gd`

### Purpose

Manages all **persistent game state** that must survive scene changes and be accessible to every node. This includes:
- Score tracking.
- Wave progression (current wave, enemies in wave, kills in wave).
- Player stats (HP, speed, damage, range, cooldown, life steal).
- High-score save/load.

### Access Pattern

```gdscript
# From any node:
$"/root/game_state".score
$"/root/game_state".player_speed
$"/root/game_state".apply_upgrade(Constants.UpgradeType.ATTACK_POWER)
$"/root/game_state".reset()
```

### State Lifecycle

1. **Game Start** (`main.gd._start_game()`):
   - `game_state.reset()` is called, restoring all values to their constants defaults.

2. **During Gameplay:**
   - Score is incremented via `add_score(points)` which also emits `score_changed`.
   - Wave counters are updated by `enemy_spawner.gd`.
   - Player stats are read by `player.gd` on every frame for movement, attack, and health.
   - Upgrades are applied via `apply_upgrade(upgrade_type)` after the player makes a selection.

3. **Wave Progression:**
   - `enemies_in_wave` is set by the spawner at wave start.
   - `enemies_killed_in_wave` is incremented by the spawner's `_on_enemy_killed` handler.
   - When `enemies_killed_in_wave >= enemies_to_spawn`, the wave-cleared signal fires.

4. **Game Over** (`main.gd._on_player_died()`):
   - `save_high_score()` is called — compares current score to `high_score` and writes to `user://highscore.dat` if a new record is set.

5. **Persistence:**
   - High score is saved to `user://highscore.dat` using `FileAccess.store_var()` / `FileAccess.get_var()`.
   - Loaded in `_ready()` via `_load_high_score()`.
   - Saved after game over via `save_high_score()`.

### Key Method: `apply_upgrade()`

This is the central upgrade dispatch. Each upgrade modifies a specific player stat:

| Upgrade | Effect |
|:--------|:-------|
| `ATTACK_POWER` | `player_attack_damage *= 1.20` |
| `ATTACK_SPEED` | `player_attack_cooldown *= 0.85` |
| `MAX_HEALTH` | `player_max_hp += 30.0`, `player_current_hp += 30.0` |
| `MOVE_SPEED` | `player_speed *= 1.10` |
| `LIFE_STEAL` | `player_life_steal = min(current + 0.05, 0.30)` |
| `ATTACK_RANGE` | `player_attack_range *= 1.15` |

---

## Comparison

| Aspect | globals.gd | game_state.gd |
|:-------|:-----------|:--------------|
| Role | Communication (signals) | Data (state) |
| Contains | 7 signal declarations | Variables + methods |
| Mutability | Send-only (emit) | Read/write from any node |
| Persistence | In-memory only | In-memory + disk (high score) |
| Singleton Path | `$"/root/globals"` | `$"/root/game_state"` |
