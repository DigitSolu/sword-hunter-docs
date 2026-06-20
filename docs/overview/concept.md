# 🎮 Concept & Vision

## Concept

**Sword Hunter** is a portrait-mode mobile action RPG where the player character stands rooted at the bottom of the screen while waves of enemies descend from the top. Combat is entirely manual — every swing requires a deliberate tap, and every dodge a quick swipe — creating a satisfying rhythm of positioning, striking, dashing, and upgrading. The game is inspired by the original *Sword Hunter* by Potato Play, reimagined as a clean, extensible Godot 4.3+ project built entirely with procedural colored shapes — no external art assets required.

The core experience revolves around three pillars:

1. **Tap to attack** — Quick taps trigger sword swings, dealing damage to all enemies within the attack arc. No auto-attack — every hit is deliberate.
2. **Swipe to dash** — Quick flicks make the character lunge in the swipe direction with full invincibility, providing a high-skill defensive tool.
3. **Rogue-lite upgrades** — After clearing each wave, players choose 1 of 3 random upgrades, building a unique loadout over the course of a run.

## Target Audience

| Segment | Description |
|:--------|:------------|
| Casual mobile gamers | Players looking for quick, satisfying sessions of 5–15 minutes |
| Action RPG fans | Players who enjoy hack 'n slash combat with progressive difficulty |
| Rogue-lite enthusiasts | Players who appreciate the risk/reward of upgrade selection between encounters |
| Godot developers | A reference project for procedural asset generation and portrait-mode mobile combat |

## Design Goals

### Touch-First Controls
Every interaction is designed for thumbs. The player **drags** left/right to move, **taps** to attack, and **swipes** quickly to dash with invincibility. There is no virtual joystick; the entire control scheme is built around three natural touch gestures.

### Short Sessions
A single run from wave 1 to game over should last roughly **10–15 minutes**. Wave count is infinite, with difficulty scaling so that average runs fall into this sweet spot. Quick retries keep the player engaged.

### Satisfying Combat Feel
Even with procedurally generated shapes, combat must feel punchy. This means:
- Screen shake on hits
- Enemy flash/color-shift on damage
- Knockback effects
- Audio feedback (placeholder beeps or synthesized SFX)
- Clear visual separation between attack wind-up, impact, and recovery

### Easy to Pick Up
No tutorial wall. The player can start the first wave within seconds of launching the app. Controls are discoverable through play: drag to move, tap to attack, swipe to dash, and the upgrade screen presents three clear choices with simple descriptions.

## Visual Direction

Since all assets are procedural colored shapes:

| Element | Visual Approach |
|:--------|:----------------|
| Player character | A bright, animated rectangle/circle composite with a "blade" shape |
| Enemies | Various polygon shapes, each type with a distinct color palette |
| Projectiles | Small circles or diamond shapes with trailing effects |
| Upgrades | Icon-like simplified shapes with color-coding by upgrade type |
| UI | Clean, flat rectangles with rounded corners, high contrast for readability |

The procedural approach means the game is infinitely reskinnable — color palettes and shape parameters can be adjusted through a single configuration file.
