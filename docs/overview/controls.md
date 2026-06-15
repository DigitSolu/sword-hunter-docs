# 🕹️ Controls

## Touch Controls

Sword Hunter uses a **touch-first** input scheme designed for portrait-mode mobile play. All interactions are built around direct touch gestures — there are no virtual buttons or joysticks.

### Movement — Drag Left / Right

The player drags horizontally anywhere on the screen's bottom half to move the character. The character follows the drag position along the X axis. Lifting the finger keeps the character at the last dragged position.

- Drag **left** → character moves left
- Drag **right** → character moves right
- Movement speed is affected by the **Move Speed** upgrade

### Attack — Tap

The player can attack in two ways:

**Auto-Attack (passive):** When an enemy enters the attack range (a horizontal arc in front of the character), the character automatically swings. This is the default combat mode.

**Tap-to-Attack (active):** The player can tap directly on an enemy sprite to execute a faster, targeted attack. This deals bonus damage and can interrupt enemy actions. This is the primary skill-expression mechanic.

| Gesture | Action | Priority |
|:--------|:-------|:---------|
| Drag anywhere on bottom half of screen | Move character horizontally | Always active |
| Tap on an enemy | Targeted attack | Overrides auto-attack for one swing |
| Tap on empty space | No action | (Reserved for future expansion) |
| Hold + flick toward enemy (planned) | Directional dash attack | Overrides movement during execution |

### Planned: Directional Dash Attack

A future control enhancement will add a **hold-and-flick** gesture:

1. **Hold** your finger on the screen (anywhere)
2. **Flick** toward an enemy
3. The character performs a **lunge attack** in that direction, dealing high damage

This adds depth to positioning and creates a risk/reward dynamic — the player commits to a direction and cannot cancel once the dash begins.

## Godot Input Map

The following input actions are defined in the Godot **Input Map** and bound to touch events.

| Input Action | Event Binding | Gesture | Notes |
|:-------------|:-------------|:--------|:------|
| `move_left` | `ui_left` (keyboard) / Screen drag < -threshold | Drag finger left | Touch threshold prevents accidental movement |
| `move_right` | `ui_right` (keyboard) / Screen drag > +threshold | Drag finger right | Same threshold as move_left |
| `attack` | Mouse left click / Touch press on enemy area | Tap enemy sprite | Raycast from touch position checks for enemy collisions |
| `touch` | Touch screen press (any position) | Raw touch down | Used for gesture start detection, shared by drag and tap handlers |
| `dash` (planned) | Long press + drag release | Hold and flick | Gesture recognition: if touch duration > 0.3s and drag velocity > threshold, trigger dash |

### Implementation Notes

- **Touch priority** is managed by gesture duration and movement distance:
  - Short touch (< 0.3s, minimal movement) → **tap** (attack)
  - Long touch with movement (> 0.3s, drag threshold exceeded) → **drag** (move)
  - Long touch with flick release (> 0.3s, high velocity on release) → **dash** (planned)
- All touch detection uses Godot's `InputEventScreenTouch` and `InputEventScreenDrag` events.
- Keyboard bindings (`ui_left`, `ui_right`, mouse click) are provided for desktop testing during development.

## Testing Controls on Desktop

For development and debugging, the game also supports keyboard and mouse:

| Desktop Input | Equivalent Touch Gesture |
|:--------------|:-------------------------|
| A / Left Arrow | Drag left |
| D / Right Arrow | Drag right |
| Left mouse click (on enemy) | Tap to attack |
| Space | Auto-attack trigger (debug) |
| Mouse hold + drag | Hold and flick dash (planned, debug) |
