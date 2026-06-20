# 🎮 Concept & Vision

## Concept

**Sword Hunter** is a portrait-mode mobile action RPG developed by **Potato Play**. The player takes on the role of **the hunter of a famed dojo**, the only hero who can resist endless waves of enemies that have infiltrated a peaceful town. Combat is entirely manual — every swing requires a deliberate tap, and every dodge a quick swipe — creating a satisfying rhythm of positioning, striking, dashing, and upgrading.

The core experience revolves around five pillars:

1. **Tap to attack** — Quick taps trigger sword swings, dealing damage to all enemies within range. No auto-attack — every hit is deliberate.
2. **Swipe to dash** — Quick flicks make the character lunge in the swipe direction with full invincibility, providing a high-skill defensive tool.
3. **Collectible swords with ultimate powers** — Earn and equip different swords, each with a unique ultimate ability that can turn the tide of battle.
4. **Skills and gear** — Collect and combine active skills to aid in battle; equip and upgrade gear sets to build your loadout.
5. **Talents and progression** — Earn talents to improve stats and gain unique traits, building your character over multiple runs.

## Target Audience

| Segment | Description |
|:--------|:------------|
| Casual mobile gamers | Players looking for quick, satisfying sessions of 5–15 minutes |
| Action RPG fans | Players who enjoy hack 'n slash combat with progressive difficulty |
| Rogue-lite enthusiasts | Players who appreciate the risk/reward of talent and gear progression |
| Beat 'em up fans | Players who enjoy simple, satisfying combat with depth through builds |

## Design Goals

### Touch-First Controls
Every interaction is designed for thumbs. The player **drags** left/right to move, **taps** to attack, and **swipes** quickly to dash with invincibility. There is no virtual joystick; the entire control scheme is built around three natural touch gestures. The game is described by players as "incredibly fun to play since you can tap and swipe."

### Short Sessions with Energy System
The original game uses an **energy system** — players spend energy points to play, making each session feel deliberate. A single run from wave 1 to game over should last roughly **5–15 minutes**. Quick retries keep the player engaged.

### Satisfying Combat Feel
Even with procedurally generated shapes, combat must feel punchy. This means:
- Screen shake on hits
- Enemy flash/color-shift on damage
- Knockback effects
- Audio feedback (placeholder beeps or synthesized SFX)
- Clear visual separation between attack wind-up, impact, and recovery

### Easy to Pick Up, Hard to Master
Controls are discoverable through play: drag to move, tap to attack, swipe to dash. Depth comes from collecting different swords (each with unique ultimate powers), combining skills, building gear sets, and earning talents.

## Core Features (Original Game)

| Feature | Description |
|:--------|:------------|
| **Swords** | Multiple unique swords, each with its own ultimate power. Earn and switch between them. |
| **Skills** | Collectible active skills that can be combined. Aid you in battle with diverse effects. |
| **Gear** | Equip and upgrade your hero with powerful sets of gear. Mix and match for bonuses. |
| **Talents** | Earn talents to improve your stats and gain unique passive traits. Persistent progression. |
| **Locations** | Multiple unique stages/locations, each with different enemy compositions and bosses. |
| **Bosses** | Powerful boss enemies with unique challenges and mechanics, not just scaled-up regular enemies. |
| **Energy System** | Play sessions cost energy points. Energy regenerates over time, encouraging short, focused sessions. |

## Visual Direction

Since all assets are procedural colored shapes:

| Element | Visual Approach |
|:--------|:----------------|
| Player character | A bright, animated rectangle/circle composite with a "blade" shape |
| Enemies | Various polygon shapes, each type with a distinct color palette (thugs, rival gangs, bosses) |
| Projectiles | Small circles or diamond shapes with trailing effects |
| Swords/Weapons | Distinct icon-like shapes with color/glow effects indicating power level |
| Upgrades | Icon-like simplified shapes with color-coding by upgrade type |
| UI | Clean, flat rectangles with rounded corners, high contrast for readability |

The procedural approach means the game is infinitely reskinnable — color palettes and shape parameters can be adjusted through a single configuration file.
