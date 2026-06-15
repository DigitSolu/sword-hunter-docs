# Constants Reference

**File:** `scripts/constants.gd`
**Class name:** `Constants` (uses `class_name` for parse-time availability)

---

## Enums

### EnemyType

```gdscript
enum EnemyType { GRUNT, SPEEDY, TANK, BOMBER, BOSS }
```

| Value | Index | Description |
|:------|:------|:------------|
| `GRUNT` | 0 | Basic enemy, moderate HP and speed |
| `SPEEDY` | 1 | Fast, fragile rush enemy |
| `TANK` | 2 | Slow, high-HP bruiser |
| `BOMBER` | 3 | Glass cannon — low HP, very high damage |
| `BOSS` | 4 | Elite enemy spawning every 5 waves |

### UpgradeType

```gdscript
enum UpgradeType {
    ATTACK_POWER,
    ATTACK_SPEED,
    MAX_HEALTH,
    MOVE_SPEED,
    LIFE_STEAL,
    ATTACK_RANGE,
}
```

| Value | Index | Description |
|:------|:------|:------------|
| `ATTACK_POWER` | 0 | Increases damage by 20% |
| `ATTACK_SPEED` | 1 | Reduces cooldown by 15% (multiply by 0.85) |
| `MAX_HEALTH` | 2 | Adds 30 flat HP |
| `MOVE_SPEED` | 3 | Increases speed by 10% |
| `LIFE_STEAL` | 4 | Adds 5% life steal (capped at 30%) |
| `ATTACK_RANGE` | 5 | Increases attack range by 15% |

---

## Numeric Constants

### Player Base Stats

| Constant | Value | Unit |
|:---------|:------|:-----|
| `PLAYER_MAX_HP` | `100.0` | Hit points |
| `PLAYER_BASE_SPEED` | `400.0` | Pixels/second |
| `PLAYER_BASE_ATTACK_DAMAGE` | `15.0` | Damage per hit |
| `PLAYER_BASE_ATTACK_RANGE` | `180.0` | Pixels (rect width) |
| `PLAYER_BASE_ATTACK_COOLDOWN` | `0.4` | Seconds |

### Enemy Stats: GRUNT

| Constant | Value | Unit |
|:---------|:------|:-----|
| `GRUNT_HP` | `20.0` | Hit points |
| `GRUNT_SPEED` | `80.0` | Pixels/second |
| `GRUNT_DAMAGE` | `8.0` | Damage per hit |
| `GRUNT_SCORE` | `10` | Score awarded on kill |

### Enemy Stats: SPEEDY

| Constant | Value | Unit |
|:---------|:------|:-----|
| `SPEEDY_HP` | `12.0` | Hit points |
| `SPEEDY_SPEED` | `180.0` | Pixels/second |
| `SPEEDY_DAMAGE` | `5.0` | Damage per hit |
| `SPEEDY_SCORE` | `15` | Score awarded on kill |

### Enemy Stats: TANK

| Constant | Value | Unit |
|:---------|:------|:-----|
| `TANK_HP` | `80.0` | Hit points |
| `TANK_SPEED` | `40.0` | Pixels/second |
| `TANK_DAMAGE` | `20.0` | Damage per hit |
| `TANK_SCORE` | `30` | Score awarded on kill |

### Enemy Stats: BOMBER

| Constant | Value | Unit |
|:---------|:------|:-----|
| `BOMBER_HP` | `10.0` | Hit points |
| `BOMBER_SPEED` | `100.0` | Pixels/second |
| `BOMBER_DAMAGE` | `35.0` | Damage per hit |
| `BOMBER_SCORE` | `20` | Score awarded on kill |

### Enemy Stats: BOSS

| Constant | Value | Unit |
|:---------|:------|:-----|
| `BOSS_HP` | `300.0` | Hit points |
| `BOSS_SPEED` | `50.0` | Pixels/second |
| `BOSS_DAMAGE` | `25.0` | Damage per hit |
| `BOSS_SCORE` | `100` | Score awarded on kill |

### Wave Parameters

| Constant | Value | Description |
|:---------|:------|:------------|
| `WAVE_BASE_ENEMIES` | `5` | Enemy count for wave 1 |
| `WAVE_ENEMY_INCREMENT` | `2` | Additional enemies per wave |
| `BOSS_WAVE_INTERVAL` | `5` | Boss spawns every N waves |

---

## UPGRADES Dictionary

```gdscript
const UPGRADES := {
    UpgradeType.ATTACK_POWER: {"name": "Attack Power", "desc": "+20% damage", "icon_color": Color.RED},
    UpgradeType.ATTACK_SPEED: {"name": "Attack Speed", "desc": "+15% attack speed", "icon_color": Color.YELLOW},
    UpgradeType.MAX_HEALTH:   {"name": "Max HP",       "desc": "+30 max health", "icon_color": Color.GREEN},
    UpgradeType.MOVE_SPEED:   {"name": "Speed",         "desc": "+10% move speed", "icon_color": Color.CYAN},
    UpgradeType.LIFE_STEAL:   {"name": "Life Steal",    "desc": "Heal 5% of damage dealt", "icon_color": Color.MAGENTA},
    UpgradeType.ATTACK_RANGE: {"name": "Range",         "desc": "+15% attack range", "icon_color": Color.ORANGE},
}
```

Each entry contains:
- **name** — Display name shown on upgrade buttons.
- **desc** — Short description of the effect.
- **icon_color** — Tint color used for the button's background StyleBoxFlat in the upgrade menu.

---

## Screen and World Constants

| Constant | Value | Description |
|:---------|:------|:------------|
| `SCREEN_W` | `1080` | Viewport width in pixels |
| `SCREEN_H` | `1920` | Viewport height in pixels |
| `PLAYER_Y` | `1600` | Player's Y position on screen |
| `ENEMY_SPAWN_Y` | `-100` | Y position where enemies spawn above screen |
