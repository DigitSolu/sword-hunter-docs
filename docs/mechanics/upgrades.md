# Upgrade System

The original Sword Hunter features multiple progression layers beyond simple stat boosts. This includes **swords** with unique ultimate powers, **collectible skills** that combine for synergies, **gear sets** with upgrade paths, and **talents** for persistent progression.

*(This page covers the prototype's current in-run upgrade system. See [Swords & Weapons](swords.md) for the weapon system, and [Progression](progression.md) for the full meta-game layer.)*

---

## In-Run Upgrades (Prototype)

After each cleared wave, the player is presented with a choice of 3 random upgrades. Choosing an upgrade permanently modifies the player's stats for the remainder of the run.

### Upgrade Constants

All upgrade definitions live in `constants.gd` as an enum and a dictionary:

```gdscript
enum UpgradeType {
    ATTACK_POWER,
    ATTACK_SPEED,
    MAX_HEALTH,
    MOVE_SPEED,
    LIFE_STEAL,
    ATTACK_RANGE,
}

const UPGRADES := {
    UpgradeType.ATTACK_POWER: {"name": "Attack Power", "desc": "+20% damage", "icon_color": Color.RED},
    UpgradeType.ATTACK_SPEED: {"name": "Attack Speed", "desc": "+15% attack speed", "icon_color": Color.YELLOW},
    UpgradeType.MAX_HEALTH: {"name": "Max HP", "desc": "+30 max health", "icon_color": Color.GREEN},
    UpgradeType.MOVE_SPEED: {"name": "Speed", "desc": "+10% move speed", "icon_color": Color.CYAN},
    UpgradeType.LIFE_STEAL: {"name": "Life Steal", "desc": "Heal 5% of damage dealt", "icon_color": Color.MAGENTA},
    UpgradeType.ATTACK_RANGE: {"name": "Range", "desc": "+15% attack range", "icon_color": Color.ORANGE},
}
```

### Upgrade Effects

| Upgrade | Stat Modified | Effect | Stacking |
|:--------|:-------------|:-------|:---------|
| ATTACK_POWER | `player_attack_damage` | × 1.20 (multiplicative) | Yes, compounds |
| ATTACK_SPEED | `player_attack_cooldown` | × 0.85 (multiplicative haste) | Yes, compounds |
| MAX_HEALTH | `player_max_hp` | +30 flat | Yes, additive |
| MOVE_SPEED | `player_speed` | × 1.10 (multiplicative) | Yes, compounds |
| LIFE_STEAL | `player_life_steal` | +0.05 (capped at 0.30) | Yes, additive to cap |
| ATTACK_RANGE | `player_attack_range` | × 1.15 (multiplicative) | Yes, compounds |

### Implementation

Upgrades are applied through `game_state.gd:apply_upgrade()`:

```gdscript
func apply_upgrade(upgrade_type: Constants.UpgradeType):
    match upgrade_type:
        Constants.UpgradeType.ATTACK_POWER:
            player_attack_damage *= 1.20
        Constants.UpgradeType.ATTACK_SPEED:
            player_attack_cooldown *= 0.85
        Constants.UpgradeType.MAX_HEALTH:
            var old_max = player_max_hp
            player_max_hp += 30.0
            player_current_hp += 30.0  # Heal for the bonus
        Constants.UpgradeType.MOVE_SPEED:
            player_speed *= 1.10
        Constants.UpgradeType.LIFE_STEAL:
            player_life_steal = min(player_life_steal + 0.05, 0.30)
        Constants.UpgradeType.ATTACK_RANGE:
            player_attack_range *= 1.15
```

### Multiplicative Stacking Example

After 3 ATTACK_POWER upgrades:
```
damage = 15 × 1.20 × 1.20 × 1.20 = 25.92
```

After 3 ATTACK_SPEED upgrades:
```
cooldown = 0.4 × 0.85 × 0.85 × 0.85 = 0.246 s
```

After 3 MAX_HEALTH upgrades:
```
max_hp = 100 + 30 + 30 + 30 = 190
```

### Life Steal Cap

Life steal is hard-capped at 30% (0.30). After reaching the cap, further LIFE_STEAL upgrades have no effect:

```gdscript
player_life_steal = min(player_life_steal + 0.05, 0.30)
```

This means the first 6 LIFE_STEAL upgrades are effective; all subsequent ones are wasted picks.

### Upgrade Menu Flow

The upgrade menu is implemented in `upgrade_menu.gd` (a `CanvasLayer`).

#### Trigger

When a wave is cleared:

```gdscript
# main.gd
func _on_wave_cleared(wave_number: int):
    await get_tree().create_timer(0.3).timeout
    upgrade_menu.show_upgrades()
```

#### Generation

`show_upgrades()` shuffles all 6 upgrade types and picks the first 3:

```gdscript
func _generate_options():
    options = []
    var all_upgrades = Constants.UpgradeType.values()
    all_upgrades.shuffle()
    for i in range(min(3, all_upgrades.size())):
        options.append(all_upgrades[i])
```

#### UI Building

Each option is rendered as a `Button` with:
- Text showing the upgrade name and description
- Custom minimum size of 400×100
- A `StyleBoxFlat` background tinted with the upgrade's `icon_color` at 30% alpha (60% on hover)
- Rounded corners (radius 8)

#### Selection Flow

1. Game is paused (`get_tree().paused = true`)
2. Player clicks an upgrade button
3. `game_state.apply_upgrade(upgrade_type)` applies the stat change
4. `globals.upgrade_chosen.emit(upgrade_type)` fires
5. Game unpauses
6. Menu hides
7. `main.start_next_wave()` is called via group call

```gdscript
func _on_upgrade_chosen(upgrade_type: Constants.UpgradeType):
    game_state.apply_upgrade(upgrade_type)
    globals.upgrade_chosen.emit(upgrade_type)

    is_active = false
    get_tree().paused = false
    hide()

    get_tree().call_group("game_manager", "start_next_wave")
```

## Future Expansion: Full Original Game Systems

The original Sword Hunter features these systems (not yet in prototype):

| System | Status | Description |
|:-------|:-------|:------------|
| **Swords** | 🔲 Planned | Multiple swords with unique ultimate powers. See [Swords & Weapons](swords.md). |
| **Skills** | 🔲 Planned | Collectible and combinable active skills with varied effects. |
| **Gear Sets** | 🔲 Planned | Equip armor/accessories with set bonuses. Upgrade gear to improve stats. |
| **Talents** | 🔲 Planned | Persistent passives earned through play. Improve stats and unlock traits across runs. |
| **Energy System** | 🔲 Planned | Stamina/energy costs per run. Regenerates over time for short sessions. |

### Upgrade Strategy Notes

- **ATTACK_POWER** and **ATTACK_SPEED** compound multiplicatively, making them powerful when stacked.
- **MAX_HEALTH** provides burst protection and a free 30 HP heal per pick.
- **MOVE_SPEED** helps kite enemies but has diminishing returns against fast types like SPEEDY.
- **LIFE_STEAL** is strong early but hits its hard cap after 6 picks (30%).
- **ATTACK_RANGE** increases the Area2D overlap zone, allowing safer positioning.
