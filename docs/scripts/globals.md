# globals.gd Reference

**File:** `scripts/globals.gd`
**Access path:** `$"/root/globals"`

---

## Overview

`globals.gd` is a minimal AutoLoad singleton that serves as the game's **global signal bus**. It extends `Node` and contains only signal declarations — no variables or methods. This pattern decouples senders from receivers and centralizes all cross-component communication.

The full script:

```gdscript
extends Node

## Global signals for the game.
## This script is AutoLoaded so all nodes can access it.

signal wave_started(wave_number)
signal wave_cleared(wave_number)
signal enemy_killed(enemy_type, position)
signal player_damaged(amount, remaining_hp)
signal player_died()
signal upgrade_chosen(upgrade_type)
signal score_changed(new_score)
```

---

## Signal Declarations

### `wave_started(wave_number: int)`

Emitted when a new wave begins, after `game_state.current_wave` has been incremented.

- **Emitters:** `main.gd.start_next_wave()`
- **Listeners:** `ui.gd` (displays and fades wave announcement text)
- **Payload:** `wave_number` — the 1-indexed wave number

### `wave_cleared(wave_number: int)`

Emitted when all enemies in the current wave have been killed.

- **Emitters:** `enemy_spawner.gd._on_enemy_killed()` (when kill count reaches target)
- **Listeners:** `main.gd` (triggers upgrade menu sequence)
- **Payload:** `wave_number` — the wave that was cleared

### `enemy_killed(enemy_type: int, position: Vector2)`

Emitted when any enemy dies, before the enemy node is freed.

- **Emitters:** `enemy.gd._die()`
- **Listeners:**
  - `enemy_spawner.gd` (one-shot connection per wave — tracks kill progress)
  - `main.gd` (permanent connection — for future effects like particles/screen shake)
- **Payload:** `enemy_type` — `Constants.EnemyType` enum value; `position` — world coordinates of death

### `player_damaged(amount: float, remaining_hp: float)`

Emitted when the player takes damage, after the HP subtraction.

- **Emitters:** `player.gd.take_damage()`
- **Listeners:** *(None currently connected — available for future HUD effects, audio, or screen shake)*
- **Payload:** `amount` — raw damage taken; `remaining_hp` — HP after damage

### `player_died()`

Emitted when the player's HP reaches zero.

- **Emitters:** `player.gd._die()`
- **Listeners:** `main.gd` (stops spawner, freezes enemies, saves high score, shows game over screen)
- **Payload:** None

### `upgrade_chosen(upgrade_type: int)`

Emitted after the player selects an upgrade and `game_state.apply_upgrade()` has been called.

- **Emitters:** `upgrade_menu.gd._on_upgrade_chosen()`
- **Listeners:** *(None currently connected — available for analytics, toast messages, or audio cues)*
- **Payload:** `upgrade_type` — `Constants.UpgradeType` enum value

### `score_changed(new_score: int)`

Emitted whenever points are added to the score via `game_state.add_score()`.

- **Emitters:** `game_state.gd.add_score()`
- **Listeners:** `ui.gd` (updates score label with a scale-pulse animation)
- **Payload:** `new_score` — the total score after addition

---

## Usage Patterns

### Emitting a signal

```gdscript
# From any node in any scene:
$"/root/globals".wave_started.emit(3)
$"/root/globals".enemy_killed.emit(Constants.EnemyType.BOSS, global_position)
```

### Connecting to a signal

```gdscript
# Permanent connection (typically in _ready):
$"/root/globals".score_changed.connect(_on_score_changed)

# One-shot connection:
$"/root/globals".enemy_killed.connect(_on_enemy_killed, CONNECT_ONE_SHOT)
```

### Disconnecting

```gdscript
# Not normally needed since singletons persist for the entire session.
# One-shot connections auto-disconnect after the first emit.
```
