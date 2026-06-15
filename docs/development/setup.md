# Setup Guide

This guide walks through cloning the Sword Hunter prototype repository and running it in Godot 4.3+.

## Prerequisites

- **Git** — for cloning the repository
- **Godot 4.3+** — the Mono or standard .NET build is not required; this is a pure GDScript project

The project uses **GDScript exclusively** — no C#, no plugins, no asset libraries. It will run with any Godot 4.3.x or 4.4.x build.

## Steps

### 1. Clone the Repository

```bash
git clone https://github.com/nousresearch/sword-hunter-prototype.git
cd sword-hunter-prototype
```

### 2. Open in Godot

1. Launch Godot 4.3+.
2. Click **Import** (or use **Project → Import** from the menu).
3. Navigate to the cloned `sword-hunter-prototype/` directory.
4. Select the `project.godot` file.
5. Click **Import & Edit**.

### 3. Run the Game

With the project open in the Godot editor:

1. Ensure the main scene is set: open **Project → Project Settings → General → Application → Run**, and confirm `Main Scene` points to `res://scenes/main.tscn`.
2. Click the **Play** button (▶) in the top-right toolbar, or press **F5**.

The game window opens at **1080×1920** (portrait mode) using the **Mobile** renderer.

### 4. Controls

| Input | Action |
|:------|:-------|
| **A / D** keys | Move left / right |
| **Space** or **Mouse click** | Attack |
| **Touch drag** (mobile / touchscreen) | Move toward touch position |
| **Screen tap** (mobile / touchscreen) | Attack |

> **Note:** On a desktop keyboard, both `move_left` and the `touch` action bind to mouse button 1. This means clicking anywhere on the screen will both move the player toward the click point and trigger an attack. Pure keyboard (A/D + Space) is the recommended desktop control scheme.

## Project Structure Overview

```
sword-hunter-prototype/
    project.godot              — Godot project configuration
    assets/
        characters/            — Sprite frame PNGs (player + 5 enemies)
            player/
            enemy_1/ … enemy_5/
    scenes/
        main.tscn              — Main game scene (entry point)
        enemy.tscn             — Enemy scene (used for all enemy types)
    scripts/
        main.gd                — Game controller, flow, screen shake
        player.gd              — Player movement, combat, animations
        enemy.gd               — Enemy state machine, stats, animations
        enemy_spawner.gd       — Wave spawning logic
        constants.gd           — Enums, stat constants, upgrade definitions
        globals.gd             — Global signal bus (autoload)
        game_state.gd          — Persistent game state (autoload)
```

## Configuration Notes

The project is configured for mobile deployment:

| Setting | Value |
|:--------|:------|
| Viewport size | 1080 × 1920 |
| Orientation | Portrait |
| Renderer | Mobile (forward+) |
| Godot feature tag | `4.3` |

The **Mobile renderer** is set both as the default and the mobile override in `project.godot`:

```gdscript
renderer/rendering_method="mobile"
renderer/rendering_method.mobile="mobile"
```

## Troubleshooting

### "Resource not found" errors on startup

Ensure all asset files are present. The game loads frames from `res://assets/characters/{name}/{anim}/{anim}_XX.png` at runtime. If any frame is missing, the `load()` call will return `null` and the SpriteFrames will have `null` entries.

Check that each character directory (player, enemy_1 through enemy_5) contains all 22 frames (2 idle + 4 walk + 4 attack + 12 death).

### Black screen on launch

If the screen is black, confirm the main scene is set to `res://scenes/main.tscn` in Project Settings. The scene's `Main` node is a `Node2D` — without the scene file, no nodes will be added to the tree.

### Controls not responding

The `move_left` input action includes both the A key and mouse button 1 events. On some systems, the mouse bindings may conflict. For keyboard-only testing, use **A** / **D** for movement and **Space** for attack.
