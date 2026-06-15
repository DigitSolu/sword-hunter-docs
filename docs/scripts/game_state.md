# game_state.gd Reference

**File:** `scripts/game_state.gd`
**Access path:** `$"/root/game_state"`

---

## Overview

`game_state.gd` is an AutoLoad singleton that manages all persistent game state. It survives scene changes and is accessible from any script via `$"/root/game_state"`. It tracks score, wave progression, player stats, and high-score persistence.

---

## Variables

### Score and Wave State

| Variable | Type | Default | Description |
|:---------|:-----|:--------|:------------|
| `score` | `int` | `0` | Total player score for the current run |
| `current_wave` | `int` | `0` | Current wave number (1-indexed during gameplay) |
| `enemies_in_wave` | `int` | `0` | Total enemies to spawn in the current wave |
| `enemies_killed_in_wave` | `int` | `0` | Enemies killed so far in the current wave |

### Player Stats

| Variable | Type | Default | Description |
|:---------|:-----|:--------|:------------|
| `player_max_hp` | `float` | `Constants.PLAYER_MAX_HP` (100.0) | Maximum hit points |
| `player_current_hp` | `float` | `Constants.PLAYER_MAX_HP` (100.0) | Current hit points |
| `player_speed` | `float` | `Constants.PLAYER_BASE_SPEED` (400.0) | Movement speed in px/s |
| `player_attack_damage` | `float` | `Constants.PLAYER_BASE_ATTACK_DAMAGE` (15.0) | Damage per attack |
| `player_attack_range` | `float` | `Constants.PLAYER_BASE_ATTACK_RANGE` (180.0) | Attack area width in px |
| `player_attack_cooldown` | `float` | `Constants.PLAYER_BASE_ATTACK_COOLDOWN` (0.4) | Seconds between attacks |
| `player_life_steal` | `float` | `0.0` | Fraction of damage healed (0.0 – 0.30) |

### High Score

| Variable | Type | Default | Description |
|:---------|:-----|:--------|:------------|
| `high_score` | `int` | `0` | All-time best score loaded from disk |

---

## Methods

### `reset()`

Restores all game state to default values. Called by `main.gd._start_game()` at the beginning of a new run.

```gdscript
func reset():
    score = 0
    current_wave = 0
    enemies_in_wave = 0
    enemies_killed_in_wave = 0
    player_max_hp = Constants.PLAYER_MAX_HP
    player_current_hp = Constants.PLAYER_MAX_HP
    player_speed = Constants.PLAYER_BASE_SPEED
    player_attack_damage = Constants.PLAYER_BASE_ATTACK_DAMAGE
    player_attack_range = Constants.PLAYER_BASE_ATTACK_RANGE
    player_attack_cooldown = Constants.PLAYER_BASE_ATTACK_COOLDOWN
    player_life_steal = 0.0
```

### `apply_upgrade(upgrade_type: Constants.UpgradeType)`

Applies a single upgrade effect to the appropriate player stat. Called by `upgrade_menu.gd._on_upgrade_chosen()` after the player makes a selection.

```gdscript
func apply_upgrade(upgrade_type: Constants.UpgradeType):
    match upgrade_type:
        Constants.UpgradeType.ATTACK_POWER:
            player_attack_damage *= 1.20
        Constants.UpgradeType.ATTACK_SPEED:
            player_attack_cooldown *= 0.85
        Constants.UpgradeType.MAX_HEALTH:
            var old_max = player_max_hp
            player_max_hp += 30.0
            player_current_hp += 30.0  # Heal for the bonus
        Constants.UpgradeType.MOVE_SPEED:
            player_speed *= 1.10
        Constants.UpgradeType.LIFE_STEAL:
            player_life_steal = min(player_life_steal + 0.05, 0.30)
        Constants.UpgradeType.ATTACK_RANGE:
            player_attack_range *= 1.15
```

### `add_score(points: int)`

Adds points to the total score and emits the `score_changed` signal. Called by `enemy.gd._die()` when an enemy is killed.

```gdscript
func add_score(points: int):
    score += points
    $"/root/globals".score_changed.emit(score)
```

### `save_high_score()`

Compares the current run's score against the stored high score. If a new record is set, writes it to disk via `FileAccess`. Called by `main.gd._on_player_died()`.

```gdscript
func save_high_score():
    if score > high_score:
        high_score = score
        var file = FileAccess.open("user://highscore.dat", FileAccess.WRITE)
        if file:
            file.store_var(high_score)
            file.close()
```

### `_load_high_score()` (private)

Loads the saved high score from disk during `_ready()`. Called automatically on game start.

```gdscript
func _load_high_score():
    var file = FileAccess.open("user://highscore.dat", FileAccess.READ)
    if file:
        high_score = file.get_var()
        file.close()
```

---

## Upgrade Effect Table

| Upgrade | `apply_upgrade()` Effect | Cumulative |
|:--------|:-------------------------|:-----------|
| **ATTACK_POWER** | `player_attack_damage *= 1.20` | +20% per pick (multiplicative) |
| **ATTACK_SPEED** | `player_attack_cooldown *= 0.85` | -15% cooldown per pick (multiplicative) |
| **MAX_HEALTH** | `player_max_hp += 30.0`; `player_current_hp += 30.0` | +30 flat HP per pick (additive) |
| **MOVE_SPEED** | `player_speed *= 1.10` | +10% per pick (multiplicative) |
| **LIFE_STEAL** | `player_life_steal = min(current + 0.05, 0.30)` | +5% per pick, capped at 30% (additive) |
| **ATTACK_RANGE** | `player_attack_range *= 1.15` | +15% per pick (multiplicative) |

---

## Stat Usage by Other Scripts

| Stat | Used By | How |
|:-----|:--------|:----|
| `score` | `enemy.gd` (via `add_score`), `game_over.gd` (display) | Added on kill, displayed on game over |
| `current_wave` | `enemy_spawner.gd`, `main.gd` | Wave counting, enemy composition, boss intervals |
| `enemies_in_wave` | `enemy_spawner.gd` | Sets spawn target count |
| `enemies_killed_in_wave` | `enemy_spawner.gd` | Tracks wave completion |
| `player_max_hp` | `player.gd`, `ui.gd` | Clamps healing, drives health bar max |
| `player_current_hp` | `player.gd`, `ui.gd` | Read for damage, drives health bar value |
| `player_speed` | `player.gd` | Sets `velocity` in `_physics_process` |
| `player_attack_damage` | `player.gd` | Passed to enemy `take_damage()` |
| `player_attack_range` | `player.gd` | Resizes `AttackArea` collision shape |
| `player_attack_cooldown` | `player.gd` | Timer duration in `_try_attack()` |
| `player_life_steal` | `player.gd` | Computes heal amount on attack |
| `high_score` | `game_over.gd` | Displayed on game over screen |
