# 🕹️ Controls

## Touch Controls

Sword Hunter uses a **touch-first** input scheme designed for portrait-mode mobile play. All interactions are built around direct touch gestures — there are no virtual buttons or joysticks.

Three gestures drive all player actions: **tap**, **drag**, and **swipe**. The gesture recognizer distinguishes them by movement distance and duration.

### Gesture Recognition

| Gesture | Condition | Action |
|:--------|:----------|:-------|
| **Tap** | Touch down → touch up, finger movement < 40px | Basic attack |
| **Swipe** | Touch down → finger moves ≥ 60px in ≤ 0.3s | Dash in swipe direction (invincible) |
| **Drag** | Touch down → hold and move finger slowly | Move character horizontally |

### Movement — Drag Left / Right

Drag anywhere on the screen to move the character horizontally. The character follows the finger position along the X axis. Lift the finger to stop.

- Drag **left** → character moves left
- Drag **right** → character moves right
- Movement speed is affected by the **Move Speed** upgrade

### Attack — Tap

Tap anywhere on the screen (quick touch & release with minimal finger movement) to perform a basic attack. The character swings in the direction they're facing, hitting all enemies within the attack arc.

- There is **no auto-attack** — you must tap to swing
- Attack has a cooldown (default 0.4s, reduced by the **Attack Speed** upgrade)
- The attack arc width scales with the **Attack Range** upgrade

### Dash — Swipe

Flick your finger quickly across the screen (≥ 60px movement in ≤ 0.3s) to dash in the swipe direction. The character lunges 300px at high speed.

- **Invincibility** during the dash — you cannot take damage
- Dash has a **1.5-second cooldown**
- Dash direction is 2D — flick up, down, left, right, or diagonally
- The attack area is disabled during the dash

| Gesture | Action | Priority |
|:--------|:-------|:---------|
| Tap anywhere on screen | Basic attack | Triggers on quick touch-release |
| Drag anywhere on screen | Move character horizontally | Continuous during finger hold |
| Quick swipe (≥ 60px, ≤ 0.3s) | Dash with invincibility | Overrides movement during execution |

## Godot Input Map

| Input Action | Event Binding | Notes |
|:-------------|:-------------|:------|
| `move_left` | KEY_A | Keyboard only |
| `move_right` | KEY_D | Keyboard only |
| `attack` | Space / Mouse left click | Keyboard/mouse attack (desktop testing) |

Touch gesture recognition is handled entirely in `player.gd:_input()` via `InputEventScreenTouch` and `InputEventScreenDrag` events — no input map actions are needed for touch controls.

## Testing Controls on Desktop

For development and debugging:

| Desktop Input | Equivalent Touch Gesture |
|:--------------|:-------------------------|
| A / Left Arrow | Drag left |
| D / Right Arrow | Drag right |
| Left mouse click | Tap to attack |
| Space | Tap to attack (debug) |
| **Shift + A/D/W/S or arrows** | Dash in that direction |
| Mouse drag | Drag to move |
