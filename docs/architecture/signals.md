# Signal Flow

All signals are declared in `globals.gd` (the AutoLoad signal bus) and emitted/connected throughout the game. This page documents every signal, its payload, and which nodes emit and listen to it.

## Signal Reference

### 1. `wave_started(wave_number)`

| Property | Value |
|:---------|:------|
| **Payload** | `wave_number: int` — the wave number (1-indexed) |
| **Emitted by** | `main.gd` — `start_next_wave()` method, after incrementing `game_state.current_wave` |
| **Connected by** | `ui.gd` — `_ready()` via `$"/root/globals".wave_started.connect(_on_wave_started)` |
| **Purpose** | Announces a new wave to the HUD for display and fade animation. |

### 2. `wave_cleared(wave_number)`

| Property | Value |
|:---------|:------|
| **Payload** | `wave_number: int` — the wave number that was cleared |
| **Emitted by** | `enemy_spawner.gd` — `_on_enemy_killed()` when `enemies_killed_in_wave >= enemies_to_spawn` |
| **Connected by** | `main.gd` — `_ready()` via `$"/root/globals".wave_cleared.connect(_on_wave_cleared)` |
| **Purpose** | Triggers the between-wave sequence: brief delay, then shows the upgrade menu. |

### 3. `enemy_killed(enemy_type, position)`

| Property | Value |
|:---------|:------|
| **Payload** | `enemy_type: int` — `Constants.EnemyType` enum value; `position: Vector2` — world position where enemy died |
| **Emitted by** | `enemy.gd` — `_die()` method, after awarding score |
| **Connected by** | `enemy_spawner.gd` — one-shot connection in `start_wave()` via `$"/root/globals".enemy_killed.connect(_on_enemy_killed, CONNECT_ONE_SHOT)`; `main.gd` — `_ready()` via `$"/root/globals".enemy_killed.connect(_on_enemy_killed)` |
| **Purpose** | (a) Tracks wave kill count in the spawner to detect wave completion. (b) Allows the main controller to trigger effects (particles, screen shake) on kill (currently a `pass` stub). |

### 4. `player_damaged(amount, remaining_hp)`

| Property | Value |
|:---------|:------|
| **Payload** | `amount: float` — damage taken; `remaining_hp: float` — HP after damage |
| **Emitted by** | `player.gd` — `take_damage()` method, after subtracting from `game_state.player_current_hp` |
| **Connected by** | *(Future use — not currently connected in code)* |
| **Purpose** | Intended for HUD damage flash effects, screen shake triggers, or audio feedback. |

### 5. `player_died()`

| Property | Value |
|:---------|:------|
| **Payload** | None |
| **Emitted by** | `player.gd` — `_die()` method, before playing death animation |
| **Connected by** | `main.gd` — `_ready()` via `$"/root/globals".player_died.connect(_on_player_died)` |
| **Purpose** | Triggers game over sequence: stops spawner, freezes enemies, saves high score, shows game over screen after a 1-second delay. |

### 6. `upgrade_chosen(upgrade_type)`

| Property | Value |
|:---------|:------|
| **Payload** | `upgrade_type: int` — `Constants.UpgradeType` enum value |
| **Emitted by** | `upgrade_menu.gd` — `_on_upgrade_chosen()` after applying the upgrade via `game_state.apply_upgrade()` |
| **Connected by** | *(Future use — not currently connected in code)* |
| **Purpose** | Intended for analytics, UI feedback (toast message), or audio cues when an upgrade is selected. |

### 7. `score_changed(new_score)`

| Property | Value |
|:---------|:------|
| **Payload** | `new_score: int` — the updated total score |
| **Emitted by** | `game_state.gd` — `add_score()` method after adding points and updating the score variable |
| **Connected by** | `ui.gd` — `_ready()` via `$"/root/globals".score_changed.connect(_on_score_changed)` |
| **Purpose** | Updates the HUD score label with a scale-pulse animation. |

## Signal Flow Diagram

```
player.gd            enemy.gd              game_state.gd
  │                     │                     │
  │  player_damaged     │                     │
  │  ─────────────────> │                     │
  │                     │                     │
  │  player_died        │                     │
  │  ─────────────────> │                     │
  │                     │                     │
  │                     │  enemy_killed       │
  │                     │  ─────────────────> │
  │                     │                     │
  │                     │                     │  score_changed
  │                     │                     │  ─────────────────>
  │                     │                     │
  │                     │                     │
                ┌───────┴─────────────────────────┘
                │
          globals (signal bus)
                │
          ┌─────┼─────┬─────┐
          │     │     │     │
     main.gd  spawner  ui   (future)
     wave_    enemy_   score_
     cleared  killed   changed
               (1-shot)
  
main.gd                ui.gd
  │                     │
  │  wave_started       │
  │  ─────────────────> │
  │                     │
  │                     │
spawner.gd             main.gd
  │                     │
  │  wave_cleared       │
  │  ─────────────────> │
  │                     │
  │                     │
enemy.gd               spawner.gd (1-shot)
  │                     │
  │  enemy_killed       │
  │  ─────────────────> │
```

## Signal Connection Summary

| Signal | Emitter | Listener(s) | Connection Type |
|:-------|:--------|:------------|:----------------|
| `wave_started` | `main.gd` | `ui.gd` | Persistent |
| `wave_cleared` | `enemy_spawner.gd` | `main.gd` | Persistent |
| `enemy_killed` | `enemy.gd` | `enemy_spawner.gd` | One-shot (per wave) |
| `enemy_killed` | `enemy.gd` | `main.gd` | Persistent |
| `player_damaged` | `player.gd` | *(none currently)* | — |
| `player_died` | `player.gd` | `main.gd` | Persistent |
| `upgrade_chosen` | `upgrade_menu.gd` | *(none currently)* | — |
| `score_changed` | `game_state.gd` | `ui.gd` | Persistent |
