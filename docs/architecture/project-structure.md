# Project Structure

## Directory Tree

```
sword-hunter-prototype/
├── project.godot              # Godot 4 project configuration
├── assets/
│   └── characters/
│       ├── player/
│       │   ├── idle/          # idle_00.png, idle_01.png
│       │   ├── walk/          # walk_00.png – walk_03.png
│       │   ├── attack/        # attack_00.png – attack_03.png
│       │   └── death/         # death_00.png – death_11.png
│       ├── enemy_1/ (grunt)
│       │   ├── idle/
│       │   ├── walk/
│       │   ├── attack/
│       │   └── death/
│       ├── enemy_2/ (speedy)
│       │   ├── idle/
│       │   ├── walk/
│       │   ├── attack/
│       │   └── death/
│       ├── enemy_3/ (tank)
│       │   ├── idle/
│       │   ├── walk/
│       │   ├── attack/
│       │   └── death/
│       ├── enemy_4/ (bomber)
│       │   ├── idle/
│       │   ├── walk/
│       │   ├── attack/
│       │   └── death/
│       └── enemy_5/ (boss)
│           ├── idle/
│           ├── walk/
│           ├── attack/
│           └── death/
├── scenes/
│   ├── main.tscn              # Main game scene (root)
│   ├── player.tscn            # Player character scene
│   ├── enemy.tscn             # Base enemy scene
│   ├── ui.tscn                # HUD overlay
│   ├── upgrade_menu.tscn      # Between-wave upgrade screen
│   └── game_over.tscn         # Game over screen
└── scripts/
    ├── constants.gd           # Enums, numeric constants, UPGRADES dict
    ├── globals.gd             # AutoLoad signal bus
    ├── game_state.gd          # AutoLoad persistent state manager
    ├── main.gd                # Main game controller
    ├── player.gd              # Player character logic
    ├── enemy.gd               # Enemy behavior (5 types)
    ├── enemy_spawner.gd       # Wave spawning logic
    ├── ui.gd                  # HUD updates
    ├── upgrade_menu.gd        # Upgrade selection UI
    └── game_over.gd           # Game over screen logic
```

## Key Files Explained

| File | Purpose |
|:-----|:--------|
| `project.godot` | Godot 4 project configuration (config_version=5, resolution 1080×1920, mobile renderer) |
| `constants.gd` | Class-name script with `EnemyType` and `UpgradeType` enums, all numeric constants (HP, speed, damage, score values per enemy type, player base stats, wave parameters), the `UPGRADES` dictionary, and screen/world constants. |
| `globals.gd` | AutoLoad singleton that serves as a global signal bus. Contains no logic — only 7 signal declarations. |
| `game_state.gd` | AutoLoad singleton that manages persistent game state: score, wave tracking, player stats, and high-score persistence to disk. |
| `main.gd` | Root scene controller: orchestrates game flow (start, wave progression, game over), connects signals, manages screen shake. |
| `player.gd` | Player character: movement via keyboard/touch, attack with area-based damage, life steal, death handling, animation setup. |
| `enemy.gd` | Enemy state-machine (DESCENDING → APPROACHING → ATTACKING → DYING) with per-type stats, animation loading, damage taking, and score award. |
| `enemy_spawner.gd` | Timer-driven enemy spawning with wave scaling, enemy-type distribution per wave tier, and boss spawn logic. |
| `ui.gd` | HUD CanvasLayer updating health bar, score label, wave label, and combo label. |
| `upgrade_menu.gd` | Pause-screen upgrade selection (3 random choices), applies upgrades via `game_state.apply_upgrade()`. |
| `game_over.gd` | Game over overlay showing final score and high score, with restart functionality. |

## Godot 4 Project Settings Summary

| Setting | Value |
|:--------|:------|
| `config/name` | Sword Hunter Prototype |
| `config/description` | A portrait-mode hack 'n slash prototype |
| `run/main_scene` | `res://scenes/main.tscn` |
| `config/features` | PackedStringArray("4.3") |
| `config/icon` | (none) |
| `window/size/viewport_width` | 1080 |
| `window/size/viewport_height` | 1920 |
| `window/size/mode` | 0 (windowed) |
| `window/size/initial_position_type` | 0 |
| `window/handheld/orientation` | 1 (portrait) |
| `renderer/rendering_method` | mobile |
| `renderer/rendering_method.mobile` | mobile |

### Input Actions

| Action Name | Bindings |
|:------------|:---------|
| `move_left` | A key, screen drag, mouse button |
| `move_right` | D key |
| `attack` | Space, mouse button (right) |
| `touch` | Screen drag, screen touch |

### AutoLoad Singletons

| Name | Path |
|:-----|:-----|
| `globals` | `res://scripts/globals.gd` |
| `game_state` | `res://scripts/game_state.gd` |
