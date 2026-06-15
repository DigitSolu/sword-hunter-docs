# Main Game Controller — `main.gd`

**File:** `res://scripts/main.gd`  
**Extends:** `Node2D`  
**Group:** `game_manager`

The main game controller manages scene setup, game flow (wave lifecycle), and the screen shake system. It is the root node of `res://scenes/main.tscn` and coordinates the player, enemy spawner, UI, upgrade menu, and game over screen.

## Scene References

| Node | Type | Purpose |
|:-----|:-----|:--------|
| `$Player` | `CharacterBody2D` | Player character |
| `$EnemySpawner` | `Node` | Wave spawning logic |
| `$UI` | `CanvasLayer` | HUD, health bar, score |
| `$UpgradeMenu` | `CanvasLayer` | Upgrade selection overlay |
| `$GameOverScreen` | `CanvasLayer` | Game over overlay |
| `$Background` | `ColorRect` | Background fill |
| `$FloorLine` | `ColorRect` | Visual floor indicator |

## Signal Connections

In `_ready()`, the controller connects to three global signals stored on the auto-loaded `/root/globals` node:

| Signal | Handler |
|:-------|:--------|
| `wave_cleared` | `_on_wave_cleared` |
| `player_died` | `_on_player_died` |
| `enemy_killed` | `_on_enemy_killed` |

These signals are emitted from `globals.gd`, which is a Node auto-loaded into the `/root` scene tree.

## Game Flow

The game follows a strict sequence of states:

```
_start_game()
    ↓
start_next_wave()  ──►  enemies spawn and fight
    ↓                        ↓
_on_wave_cleared() ◄──  all enemies killed
    ↓
upgrade_menu.show_upgrades()
    ↓  (player selects upgrade)
start_next_wave()  ──►  next wave begins
    ↓
_on_player_died() ◄──  player HP reaches 0
    ↓
game_over_screen.show_game_over()
```

### `_start_game()`

Called at the end of `_ready()`. It resets the auto-loaded `game_state` (clears score, current wave, and all player stats back to defaults), positions the player at the bottom center of the screen (`Constants.SCREEN_W / 2`, `Constants.PLAYER_Y`), and after a 0.5-second delay, calls `start_next_wave()`.

### `start_next_wave()`

Increments `game_state.current_wave` by 1, emits the `wave_started` global signal (which the UI uses to display a wave announcement), waits 0.5 seconds, then tells the spawner to begin spawning for that wave via `spawner.start_wave(wave)`.

### `_on_wave_cleared(wave_number: int)`

Connected to the `wave_cleared` signal. Emitted by the enemy spawner when all enemies in the current wave have been killed. This function waits 0.3 seconds, then shows the upgrade menu via `upgrade_menu.show_upgrades()`. The player selects an upgrade, and after the upgrade is applied, the game manager is expected to call `start_next_wave()` again.

### `_on_enemy_killed(_enemy_type: int, _position: Vector2)`

A placeholder handler connected for future use — e.g., spawning particle effects or triggering screen shake on boss kills. Currently empty (`pass`).

### `_on_player_died()`

Connected to the `player_died` signal emitted by `player.gd` after the death animation finishes. This function:

1. Stops the spawner via `spawner.stop_spawning()`.
2. Disables physics processing on all nodes in the `enemy` group — freezing them in place.
3. Saves the high score via `game_state.save_high_score()`.
4. Waits 1.0 second, then shows the game over screen via `game_over_screen.show_game_over()`.

## Screen Shake System

The controller provides a lightweight screen shake effect that displaces the entire `Node2D` using a tween.

### `shake_screen(duration: float, strength: float)`

Creates a `Tween` that applies 6 random offsets over the specified duration. Each offset is a random value in the range `[-strength, strength]` on both axes, applied at evenly spaced intervals. The final callback resets the offset to `(0, 0)`.

**Usage from other scripts:**

```gdscript
get_node("/root/Main").shake_screen(0.15, 8.0)
```

This is called by `player.gd` in `take_damage()` with a duration of 0.15 seconds and a strength of 8.0 pixels.

### `_apply_shake(ox: float, oy: float)`

Sets `position` to the given offset vector, displacing the entire scene tree under the `Main` node.

## Constants and Autoloads Referenced

| Reference | Type | Description |
|:----------|:-----|:------------|
| `/root/game_state` | Autoload (`game_state.gd`) | Wave counter, score, player stats |
| `/root/globals` | Autoload (`globals.gd`) | Signal bus |
| `Constants.SCREEN_W` | 1080 | Viewport width |
| `Constants.PLAYER_Y` | 1600 | Player's Y position on screen |
