# Scoring & Progression

Score accumulates from enemy kills and persists between runs via a high score file. The game ends when the player's HP reaches 0, at which point the final score and all-time best are displayed.

---

## Scoring

Each enemy type awards a fixed score value on death, defined in `constants.gd`:

| Enemy Type | Score Value |
|---|---|
| GRUNT | 10 |
| SPEEDY | 15 |
| TANK | 30 |
| BOMBER | 20 |
| BOSS | 100 |

### Adding Score

When an enemy dies, `enemy.gd:_die()` calls `game_state.add_score(score_value)`:

```gdscript
# enemy.gd
func _die():
    state = State.DYING
    game_state.add_score(score_value)
    globals.enemy_killed.emit(enemy_type, position)
    # ...
```

```gdscript
# game_state.gd
func add_score(points: int):
    score += points
    globals.score_changed.emit(score)
```

The `score_changed` signal drives the in-game UI score display in real time.

---

## High Score Persistence

High scores are saved to `user://highscore.dat` using Godot's `FileAccess` serialization protocol.

### Saving

On player death, `Main.gd:_on_player_died()` calls `game_state.save_high_score()`:

```gdscript
func save_high_score():
    if score > high_score:
        high_score = score
        var file = FileAccess.open("user://highscore.dat", FileAccess.WRITE)
        if file:
            file.store_var(high_score)
            file.close()
```

The score is only written to disk if it exceeds the current high score — no new file is created for a failed run.

### Loading

On game start, `game_state.gd:_ready()` calls `_load_high_score()`:

```gdscript
func _load_high_score():
    var file = FileAccess.open("user://highscore.dat", FileAccess.READ)
    if file:
        high_score = file.get_var()
        file.close()
```

If no high score file exists (first launch), `high_score` remains at its default value of `0`.

---

## Game State Reset

When a new game begins, `game_state.reset()` restores all player stats to their base values:

```gdscript
func reset():
    score = 0
    current_wave = 0
    enemies_in_wave = 0
    enemies_killed_in_wave = 0
    player_max_hp = Constants.PLAYER_MAX_HP         # 100
    player_current_hp = Constants.PLAYER_MAX_HP     # 100
    player_speed = Constants.PLAYER_BASE_SPEED      # 400
    player_attack_damage = Constants.PLAYER_BASE_ATTACK_DAMAGE   # 15
    player_attack_range = Constants.PLAYER_BASE_ATTACK_RANGE     # 180
    player_attack_cooldown = Constants.PLAYER_BASE_ATTACK_COOLDOWN  # 0.4
    player_life_steal = 0.0
```

Note: `reset()` does **not** clear `high_score` — that value persists across all runs.

---

## Game Over Flow

The complete death-to-restart sequence:

1. **Player HP reaches 0** — `player.gd:_die()` is called
2. **Death animation** — Plays 12-frame death sequence, waits for completion
3. **0.5s delay** — Brief pause before transition
4. **`main.gd:_on_player_died()`** is called via `"game_manager"` group call
5. **Spawner stops** — `spawner.stop_spawning()`
6. **Enemies frozen** — All enemies in group `"enemy"` have `set_physics_process(false)`
7. **High score saved** — `game_state.save_high_score()`
8. **1.0s delay** — Dramatic pause
9. **Game over screen shown** — `game_over_screen.show_game_over()`

```gdscript
# main.gd
func _on_player_died():
    spawner.stop_spawning()

    for enemy in get_tree().get_nodes_in_group("enemy"):
        if enemy.has_method("set_physics_process"):
            enemy.set_physics_process(false)

    game_state.save_high_score()

    await get_tree().create_timer(1.0).timeout
    game_over_screen.show_game_over()
```

---

## Game Over Screen

The game over screen (`game_over.gd`, a `CanvasLayer`) displays:

| Element | Content |
|---|---|
| Title | "GAME OVER" |
| Score | `Score: {current_score}` |
| Best | `Best: {high_score}` |
| Button | "Restart" — calls `get_tree().reload_current_scene()` |

```gdscript
func show_game_over():
    title_label.text = "GAME OVER"
    score_label.text = "Score: %d" % game_state.score
    high_score_label.text = "Best: %d" % game_state.high_score
    show()
    # Animate in
    panel.modulate = Color(1, 1, 1, 0)
    var tween = create_tween()
    tween.tween_property(panel, "modulate", Color.WHITE, 0.5)
    tween.set_delay(0.3)
```

### Restart

The restart button calls `get_tree().reload_current_scene()`, which:

1. Re-initializes the Main scene
2. Calls `game_state.reset()` to clear all stats
3. Starts a new game at wave 1 with base stats
4. **Preserves** the high score in memory and on disk

```gdscript
func _on_restart_pressed():
    get_tree().paused = false
    get_tree().reload_current_scene()
```

---

## Progression Loop Diagram

```
Run Start
    → game_state.reset()
    → Wave 1 begins
    → Kill enemies → add_score()
    → Wave cleared → upgrade menu
    → Pick upgrade → stats increase
    → Next wave (harder)
    → ... loop until death ...
    → Game over screen (score + high score)
    → Restart → back to Run Start
```

The high score persists across all restarts and game sessions, providing a long-term progression target.
