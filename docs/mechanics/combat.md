# Combat System

The player character auto-targets and attacks enemies within range via an `Area2D` overlap check. Combat is triggered by player input — either a tap (touch) or a dedicated attack button — and proceeds through a cooldown-gated hit flow.

---

## Attack Flow

The full hit flow from player input to damage application:

1. **Input Detection** — `player.gd:_input()` catches the `attack` action or a touch event.
2. **Cooldown Gate** — `_try_attack()` checks the `can_attack` boolean. If `false`, the attack is skipped.
3. **Attack Lock** — `can_attack` is set to `false`.
4. **Visual Effect** — The attack animation plays and the `SlashEffect` GPUParticles2D restarts.
5. **Overlap Check** — `attack_area.has_overlapping_bodies()` queries the `AttackArea` Area2D.
6. **Enemy Iteration** — Each overlapping body is checked: must be in group `"enemy"` and have `take_damage()`.
7. **Damage Application** — Calls `body.take_damage(game_state.player_attack_damage)`.
8. **Life Steal** — If `player_life_steal > 0`, a heal for `damage * life_steal %` is applied (capped at max HP).
9. **Cooldown Reset** — A `SceneTreeTimer` of duration `player_attack_cooldown` is awaited, then `can_attack` is restored to `true`.

### GDScript: Attack Flow

```gdscript
# player.gd
func _try_attack():
    if not can_attack:
        return

    can_attack = false

    # Visual effect
    sprite.play("attack")
    slash_effect.restart()
    slash_effect.emitting = true

    # Check for enemies in range
    if attack_area.has_overlapping_bodies():
        for body in attack_area.get_overlapping_bodies():
            if body.is_in_group("enemy") and body.has_method("take_damage"):
                body.take_damage(game_state.player_attack_damage)
                # Life steal
                if game_state.player_life_steal > 0:
                    var heal = game_state.player_attack_damage * game_state.player_life_steal
                    heal_player(heal)

    # Cooldown
    await get_tree().create_timer(game_state.player_attack_cooldown).timeout
    can_attack = true
```

---

## Attack Area

The `AttackArea` is an `Area2D` child of the player scene with a rectangular `CollisionShape2D`.

| Property | Value |
|---|---|
| Shape type | `RectangleShape2D` |
| Width | `player_attack_range` (default: 180, scales with Range upgrades) |
| Height | Fixed (covers player's vertical attack zone) |

The attack area width is updated dynamically when the player's attack range changes:

```gdscript
func _setup_attack_area():
    var rect = attack_shape.shape as RectangleShape2D
    if rect:
        rect.size.x = game_state.player_attack_range
```

---

## Player Taking Damage

When an enemy reaches **ATTACKING** state, it fires an internal `AttackTimer` that calls `player.take_damage()` on timeout.

### Damage Response Sequence

1. **HP Reduction** — `game_state.player_current_hp -= amount`
2. **Signal Emission** — `globals.player_damaged.emit(amount, remaining_hp)` (drives UI health bar updates)
3. **Damage Flash** — Sprite modulate set to `Color.RED` for 0.1s, then back to `Color.WHITE`
4. **Screen Shake** — Calls `Main.shake_screen(0.15, 8.0)` for a small camera jolt
5. **Death Check** — If HP reaches 0, `_die()` is called

```gdscript
func take_damage(amount: float):
    if is_dead:
        return

    game_state.player_current_hp -= amount
    globals.player_damaged.emit(amount, game_state.player_current_hp)

    # Flash red
    sprite.modulate = Color.RED
    await get_tree().create_timer(0.1).timeout
    sprite.modulate = Color.WHITE

    # Screen shake
    if has_node("/root/Main"):
        var main = get_node("/root/Main")
        if main.has_method("shake_screen"):
            main.shake_screen(0.15, 8.0)

    if game_state.player_current_hp <= 0:
        _die()
```

---

## Life Steal

Life steal is a percentage-based heal applied on each successful attack. The heal amount is:

```
heal = player_attack_damage × player_life_steal
```

The heal is capped so the player's current HP never exceeds `player_max_hp`:

```gdscript
func heal_player(amount: float):
    game_state.player_current_hp = min(
        game_state.player_current_hp + amount,
        game_state.player_max_hp
    )
```

Life steal is capped at **30%** maximum — no amount of LIFE_STEAL upgrades can exceed this.

---

## Screen Shake

Screen shake is driven by a tween in `Main.gd`. It applies random position offsets across 6 steps over the shake duration.

```gdscript
func shake_screen(duration: float, strength: float):
    var tween = create_tween()
    for i in range(6):
        var offset_x = randf_range(-strength, strength)
        var offset_y = randf_range(-strength, strength)
        tween.tween_callback(_apply_shake.bind(offset_x, offset_y)).set_delay(i * duration / 6)
    tween.tween_callback(_apply_shake.bind(0, 0))
```

---

## Base Player Stats

| Stat | Base Value | Affected By |
|---|---|---|
| Max HP | 100 | MAX_HEALTH upgrade |
| Move Speed | 400 px/s | MOVE_SPEED upgrade |
| Attack Damage | 15 | ATTACK_POWER upgrade |
| Attack Range | 180 px | ATTACK_RANGE upgrade |
| Attack Cooldown | 0.4 s | ATTACK_SPEED upgrade |
| Life Steal | 0% | LIFE_STEAL upgrade |

---

## Death

When the player's HP reaches 0:

1. `is_dead` flag is set to `true`
2. `globals.player_died.emit()` fires
3. The death animation plays (12 frames, 8 FPS, non-looping)
4. After a 0.5s delay, `Main.on_player_died()` is called via group call `"game_manager"`
5. The spawner stops, all enemies freeze, the high score is saved, and the game over screen appears
