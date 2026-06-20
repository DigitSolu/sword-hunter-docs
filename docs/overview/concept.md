# 🎮 Concept & Vision

## Concept

**Sword Hunter** is a portrait-mode mobile action **hack 'n slash** game developed by **Potato Play Pte. Ltd.** (Singapore). The game was available on both **iOS and Android** (now end-of-life, last updated May 2024, version 1.3.8).

The player takes on the role of **Mistery Girl (Mystery Girl)**, the hunter of a famed dojo and the only hero who can resist the endless waves of thugs and rival gangs that have infiltrated a peaceful town. Combat is entirely manual — every swing requires a deliberate tap, and every dodge a quick swipe — creating a satisfying rhythm of positioning, striking, dashing, and upgrading across **7+ chapters** with **1-20 stages each**.

The game's tagline: **"Nonstop Hack n Slash"**

## Core Features

| Feature | Description |
|:--------|:------------|
| **Swords with Ultimate Powers** | Multiple unique blades (e.g., "Sword Light"), each with a powerful ultimate ability. Earn and switch between them. |
| **Collectible Skills** | Active abilities that you collect and combine for synergies. Slot them before each run. |
| **Gear Sets** | Equip armor and accessories with set bonuses. Upgrade gear to increase stats. |
| **Talents (Persistent)** | Permanent passives earned through play. Improve base stats and unlock unique traits across all runs. |
| **Multiple Locations** | Tons of unique stages/locations with different enemy types and themes. |
| **Boss Fights** | Powerful bosses with unique mechanics (e.g., "BOSS 7 - Robot MARK GANSO"). |
| **Energy System** | Play sessions cost energy/stamina points. Energy regenerates over time, encouraging short 5–15 minute sessions. |

## Target Audience

| Segment | Description |
|:--------|:------------|
| Casual mobile gamers | Players looking for quick, satisfying sessions of 5–15 minutes |
| Hack 'n slash fans | Players who enjoy nonstop combat with satisfying swordplay |
| RPG fans | Players who appreciate gear, skills, talents, and build variety |
| Beat 'em up enthusiasts | Players who enjoy simple controls with depth through progression systems |

## Design Goals

### Touch-First Controls
Every interaction is designed for thumbs. The player **drags** left/right to move, **taps** to attack, and **swipes** quickly to dash with invincibility. There is no virtual joystick; the entire control scheme is built around three natural touch gestures. Players describe the game as "incredibly fun to play since you can tap and swipe."

### Short Sessions with Energy System
The original game uses an **energy system** — players spend energy points to play, making each session feel deliberate and encouraging repeat visits over time.

### Satisfying Combat Feel
Combat must feel punchy:
- Screen shake on hits
- Enemy flash/color-shift on damage
- Knockback effects
- Audio feedback
- Clear visual separation between attack wind-up, impact, and recovery

### Easy to Pick Up, Hard to Master
Controls are discoverable through play: drag to move, tap to attack, swipe to dash. Depth comes from collecting different swords (each with unique ultimate powers), combining skills, building gear sets, and earning talents that persist across runs.

## Game Structure (Original Game)

```
Meta Layer (persistent between runs)
├── Sword Collection — earn, upgrade, select different blades
├── Skill Collection — find, combine, equip active abilities
├── Gear Inventory — loot, upgrade, set bonuses
└── Talent Tree — invest points, unlock permanent passives

Stage Progression
├── Chapter 1: Stages 1-3 through 1-10+ (introductory)
├── Chapter 2-3: Stages with new enemy types
├── Chapter 4: Mid-game challenges
├── Chapter 5-6: Advanced enemies + gear
├── Chapter 7+: End-game bosses (e.g., Boss 7: Robot MARK GANSO)
└── Boss Stages: Unique boss encounters at key intervals

Per-Run Flow
├── Spend energy to enter a stage
├── Fight waves of thugs and rival gangs
├── Tap to attack, swipe to dash, drag to position
├── Use sword ultimate power when gauge fills
├── Clear stage → earn coins, exp, equipment drops
└── Game over → retain earned gear/talents
```

## Visual Direction

The original game uses 2D sprite artwork with:

| Element | Description |
|:--------|:------------|
| Player character | "Mistery Girl" — a female dojo hunter with animated sword attacks |
| Enemies | Various thugs, rival gang members, and themed enemies per location |
| Swords | Distinct weapon sprites with glowing effects indicating power level |
| UI | Health bar, energy display, sword ultimate gauge, skill slots, gear slots |
| Backgrounds | Different themed locations per chapter (town, outskirts, stronghold, etc.) |
