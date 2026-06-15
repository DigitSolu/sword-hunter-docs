# Scene Tree

## Main Scene Hierarchy

The root scene is `main.tscn`. All gameplay is composed under a single `Node2D` root.

```
Main (Node2D)
├── Background (ColorRect)
├── FloorLine (ColorRect)
├── Player (CharacterBody2D) — instanced from player.tscn
│   ├── AnimatedSprite (AnimatedSprite2D)
│   │   └── SlashEffect (GPUParticles2D)
│   ├── CollisionShape2D (RectangleShape2D)
│   ├── AttackArea (Area2D)
│   │   └── AttackShape (CollisionShape2D)
│   └── HPBar (ProgressBar)
├── EnemySpawner (Node)
├── UI (CanvasLayer) — instanced from ui.tscn
│   ├── HealthBar (TextureProgressBar)
│   │   └── HealthLabel (Label)
│   ├── ScoreLabel (Label)
│   ├── WaveLabel (Label)
│   └── ComboLabel (Label)
├── UpgradeMenu (CanvasLayer) — instanced from upgrade_menu.tscn
│   └── CenterContainer (CenterContainer)
│       └── Panel (Panel)
│           └── VBoxContainer (VBoxContainer)
│               ├── TitleLabel (Label)
│               └── ButtonsContainer (VBoxContainer)
└── GameOverScreen (CanvasLayer) — instanced from game_over.tscn
    └── CenterContainer (CenterContainer)
        └── Panel (Panel)
            └── VBoxContainer (VBoxContainer)
                ├── TitleLabel (Label)
                ├── ScoreLabel (Label)
                ├── HighScoreLabel (Label)
                └── RestartButton (Button)
```

## Node Roles

### Main (Node2D)
- Root game controller using `main.gd`.
- Manages game flow: start, wave transitions, game over.
- Stores `@onready` references to all direct children.
- Belongs to group `game_manager`.
- Handles screen shake by tweening the node's own `position`.

### Background (ColorRect)
- Full-screen dark rectangle (`Color(0.08, 0.08, 0.18)`).
- Mouse filter set to `Ignore` (passes clicks through).

### FloorLine (ColorRect)
- Thin horizontal line at Y=1480 marking the player's arena floor.
- Mouse filter set to `Ignore`.

### Player (CharacterBody2D)
- Player character, instanced from `player.tscn`.
- Belongs to group `player`.
- **AnimatedSprite:** Displays idle/walk/attack/death animations.
- **SlashEffect:** GPU particle burst on attack.
- **CollisionShape2D:** 40×60 rectangle for movement/hit detection.
- **AttackArea:** Area2D for detecting enemies within attack range; shape is dynamically resized via `player_attack_range`.
- **HPBar:** Progress bar above player showing health (green).

### EnemySpawner (Node)
- Timer-driven spawn controller using `enemy_spawner.gd`.
- Creates `Enemy` instances dynamically (not pre-placed in scene).
- Enemies are added as children of EnemySpawner at runtime.

### UI (CanvasLayer, layer=1)
- HUD overlay using `ui.gd`.
- **HealthBar:** Full-width TextureProgressBar at top of screen with gradient tint.
- **HealthLabel:** Text overlay showing "current / max" HP.
- **ScoreLabel:** Top-right score display.
- **WaveLabel:** Centered wave announcement, fades out after 1.5s.
- **ComboLabel:** Below wave label (currently placeholder).

### UpgradeMenu (CanvasLayer, layer=2)
- Between-wave upgrade selection using `upgrade_menu.gd`.
- Starts hidden; shown when `show_upgrades()` is called.
- Pauses the game tree (`get_tree().paused = true`).
- **CenterContainer/Panel:** Dark semi-transparent panel with title and button container.
- **ButtonsContainer:** Dynamically populated with 3 upgrade buttons at runtime.

### GameOverScreen (CanvasLayer, layer=3)
- Game over overlay using `game_over.gd`.
- Starts hidden; shown when `show_game_over()` is called.
- **TitleLabel:** "GAME OVER" in red.
- **ScoreLabel:** Final score.
- **HighScoreLabel:** All-time best score in gold.
- **RestartButton:** "TAP TO RESTART" — emits `pressed` signal connected to `_on_restart_pressed()` which reloads the scene.

## Dynamically Created Nodes

Enemies are created at runtime by `EnemySpawner`. Each enemy has this structure:

```
Enemy (CharacterBody2D) — belongs to group "enemy"
├── AnimatedSprite (AnimatedSprite2D)
├── CollisionShape2D (RectangleShape2D 40×40)
├── HPBar (ProgressBar)
└── AttackTimer (Timer, 1.0s one-shot)
```

## Scene Connections

| Source Node | Signal | Target | Method |
|:------------|:-------|:-------|:-------|
| RestartButton | `pressed` | GameOverScreen | `_on_restart_pressed()` |

All other connections are made in `_ready()` via code (see [Signals](signals.md) for the full signal flow).
