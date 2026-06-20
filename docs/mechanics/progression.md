# Scoring & Progression

The original Sword Hunter features multiple progression layers that persist across runs. This page documents the current prototype's scoring system and the planned full progression for the original game.

---

## Current Prototype: Score & High Score

Score accumulates from enemy kills and persists between runs via a high score file. The game ends when the player's HP reaches 0, at which point the final score and all-time best are displayed.

### Scoring

Each enemy type awards a fixed score value on death, defined in `constants.gd`:

| Enemy Type | Score Value |
|:-----------|:------------|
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

### High Score Persistence

High scores are saved to `user://highscore.dat` using Godot's `FileAccess` serialization protocol.

#### Saving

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

The score is only written to disk if it exceeds the current high score.

#### Loading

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

## Original Game: Full Progression Systems

The original **Sword Hunter by Potato Play** features multiple progression layers beyond simple score chasing. These are documented here for future implementation.

### 1. Swords (Weapons)

| Feature | Description |
|:--------|:------------|
| **Multiple swords** | Earn and equip different swords, each with unique stats and an **ultimate power** |
| **Ultimate powers** | Active abilities like fire AoE, freeze, lightning strike, invisibility, heal, spin attack |
| **Rarity tiers** | Common (white) → Rare (blue) → Epic (purple) → Legendary (gold) |
| **Acquisition** | Enemy drops, boss rewards, stage completion, in-app purchases |
| **Slot** | Equip one sword at a time; swap between runs |

See [Swords & Weapons](swords.md) for detailed sword archetypes and mechanics.

### 2. Skills

| Feature | Description |
|:--------|:------------|
| **Active skills** | Collectible abilities that aid in battle with diverse effects |
| **Combination** | Skills can be combined for synergies and enhanced effects |
| **Slots** | Equip a limited number of skills before each run |
| **Acquisition** | Enemy drops, chests, stage rewards |

### 3. Gear Sets

| Feature | Description |
|:--------|:------------|
| **Equipment slots** | Armor, accessories, etc. with individual stats |
| **Set bonuses** | Equipping matching set items grants bonus effects |
| **Upgrade path** | Gear can be upgraded to improve base stats |
| **Acquisition** | Stage rewards, boss drops, shop |

### 4. Talents (Persistent)

| Feature | Description |
|:--------|:------------|
| **Passive traits** | Permanent improvements to stats and unique abilities |
| **Earn through play** | Gain talent points by playing and completing stages |
| **Cross-run persistence** | Talents carry over between all runs |
| **Build variety** | Choose which talents to invest in for different playstyles |

### 5. Energy System

| Feature | Description |
|:--------|:------------|
| **Stamina cost** | Each run costs energy points |
| **Regeneration** | Energy regenerates over real time |
| **Session design** | Encourages short, focused play sessions (5-15 min) |
| **Energy cap** | Maximum energy storage with regeneration to cap |

---

## Progression Loop Diagram

### Current Prototype
```
Run Start
    → game_state.reset() → Wave 1 begins
    → Kill enemies → add_score()
    → Wave cleared → upgrade menu (pick 1 of 3)
    → Next wave (harder) → ... loop until death ...
    → Game over (score + high score)
    → Restart → back to Run Start
```

### Original Game (Planned)
```
Meta Layer (persistent)
    ├── Talent Tree — invest points, unlock passives
    ├── Sword Collection — earn, upgrade, select
    ├── Skill Collection — find, combine, equip
    └── Gear Inventory — loot, upgrade, set bonuses

Run Layer
    → Spend energy to enter a stage
    → Fight waves of enemies
    → Earn coins, exp, equipment drops
    → Clear stage → rewards screen
    → Return to hub — upgrade gear, allocate talents
    → Enter next stage (higher difficulty)
    → ... loop until ...
    → Game over (loss) → retain earned gear/talents
```

---

## Game Over Flow

### Current Prototype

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

### Game Over Screen

The game over screen (`game_over.gd`, a `CanvasLayer`) displays:

| Element | Content |
|:--------|:--------|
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
