# Characters — Sprite Directory Structure and Mapping

Sword Hunter has **6 characters** total: 1 player and 5 enemy types. Each character has a dedicated directory under `assets/characters/` containing 4 animation subdirectories with individual frame PNG files.

## Character Overview

| ID | Directory | Type | In-Game Enemy | Notes |
|:---|:----------|:-----|:--------------|:------|
| `player` | `assets/characters/player/` | Player character | — | Hero controlled by the player |
| `enemy_1` | `assets/characters/enemy_1/` | Enemy | Grunt | Basic enemy, moderate HP/speed |
| `enemy_2` | `assets/characters/enemy_2/` | Enemy | Speedy | Fast, low HP |
| `enemy_3` | `assets/characters/enemy_3/` | Enemy | Tank | Slow, high HP/damage |
| `enemy_4` | `assets/characters/enemy_4/` | Enemy | Bomber | Low HP, very high damage |
| `enemy_5` | `assets/characters/enemy_5/` | Enemy | Boss | Extremely high HP, appears every 5th wave |

## Directory Structure

Each character follows this exact folder layout:

```
assets/characters/{name}/
    {name}_sheet.png         (optional — full spritesheet for reference)
    idle/
        idle_00.png
        idle_01.png
    walk/
        walk_00.png
        walk_01.png
        walk_02.png
        walk_03.png
    attack/
        attack_00.png
        attack_01.png
        attack_02.png
        attack_03.png
    death/
        death_00.png
        death_01.png
        ...
        death_11.png
```

### Frame Naming Convention

All frame files follow a strict zero-padded two-digit pattern:

```
{animation_name}_{NN}.png
```

- `{animation_name}` — one of `idle`, `walk`, `attack`, `death`
- `{NN}` — zero-padded frame index starting at 00

Examples: `idle_00.png`, `walk_03.png`, `attack_01.png`, `death_11.png`

There are no `.godot` resource files, `.tres` animation libraries, or `.import` files alongside these images — all animation metadata is constructed at runtime in GDScript.

## Character-to-Enemy Mapping

The mapping between `Constants.EnemyType` enum values and character sprite directories is handled in `enemy_spawner.gd`:

| `EnemyType` | Character Directory |
|:------------|:--------------------|
| `GRUNT` | `enemy_1` |
| `SPEEDY` | `enemy_2` |
| `TANK` | `enemy_3` |
| `BOMBER` | `enemy_4` |
| `BOSS` | `enemy_5` |

The `character_type` string is set on the enemy instance by the spawner:

```gdscript
enemy.enemy_type = enemy_type
enemy.character_type = character_type
```

Then in `enemy.gd`'s `_ready()`, the animation setup function loads frames from:

```gdscript
res://assets/characters/{character_type}/{anim}/{anim}_XX.png
```

For the player, the path is hardcoded to `"player"` in `player.gd`:

```gdscript
res://assets/characters/player/{anim}/{anim}_XX.png
```

## Frame File Counts Per Character

| Animation | File Count | Files |
|:----------|:-----------|:------|
| `idle` | 2 | `idle_00.png`, `idle_01.png` |
| `walk` | 4 | `walk_00.png` – `walk_03.png` |
| `attack` | 4 | `attack_00.png` – `attack_03.png` |
| `death` | 12 | `death_00.png` – `death_11.png` |
| **Total** | **22** | |

Each character directory contains exactly **22 frame PNG files** across 4 animation subdirectories. With 6 characters, the full asset tree contains **132 frame files** plus 6 optional spritesheet references.
