# ⚔️ Core Gameplay Loop

## Overview

The gameplay loop of Sword Hunter is a tight cycle of combat, survival, and progression. Each run begins with the player entering a stage and continues until the player's health is depleted or all enemies are cleared. The player can earn swords, skills, gear, and talents to build their loadout over multiple runs.

## Step-by-Step Loop

```mermaid
flowchart TD
    A[🏁 Enter Stage] --> B[👾 Enemies Spawn from Sides + Top]
    B --> C{Player Taps?}
    C -->|Yes| D[⚔️ Attack Swing]
    C -->|No| E{Player Swipes?}
    E -->|Yes| F[💨 Dash with Invincibility]
    E -->|No| G[↔️ Drag to Position]
    D --> H{All Enemies Dead?}
    F --> H
    G --> B
    H -->|No| B
    H -->|Yes| I[🏆 Stage Cleared — Rewards]
    I --> J[🔄 Next Stage — Harder Enemies]
    J --> B
    D --> K{Player HP ≤ 0?}
    K -->|Yes| L[💀 Game Over]
    K -->|No| H
    L --> M[🔄 Retry]
    M --> A
```

## Detailed Breakdown

### 1. Player Positioned at Bottom of Screen
The player character starts at the bottom of the screen. Movement is horizontal (left/right) via touch drag. The player fights enemies that approach from the top and sides.

### 2. Enemies Spawn and Approach
Enemies appear at the edges of the screen and move toward the player. Each stage introduces different enemy compositions — thugs, rival gang members, and special enemies. Boss stages feature a single powerful enemy with unique mechanics.

### 3. Combat — Tap to Attack, Swipe to Dash

| Action | Trigger | Effect |
|:-------|:--------|:-------|
| Basic attack | Tap anywhere on screen | The hero swings, dealing base damage to all enemies in range |
| Dash | Quick swipe (≥ 60px, ≤ 0.3s) | Lunge in swipe direction with invincibility |
| Movement | Hold and drag | Move character horizontally |

There is **no auto-attack** — every swing requires a deliberate tap. The dash is your primary defensive tool, granting brief invincibility to escape enemy attacks.

### 4. Stage Completion & Rewards
When all enemies on screen are defeated, the stage is cleared. Players earn:
- **Coins or currency** for upgrades and gear
- **Experience** toward talents
- **Sword/Skill drops** (chance) from bosses and elite enemies

### 5. Progression Systems

The original game features multiple progression layers:

| System | Description |
|:-------|:------------|
| **Swords** | Multiple unique blades, each with an **ultimate power**. Earn swords as drops or rewards. Equip one at a time. |
| **Skills** | Active abilities you collect and combine. Slot them before a run for varied playstyles. |
| **Gear Sets** | Equip armor and accessories with set bonuses. Upgrade gear to increase stats. |
| **Talents** | Permanent passives earned through play. Improve stats and unlock unique traits that persist across runs. |

### 6. Escalating Difficulty
Each subsequent stage increases in difficulty:
- **Enemy count** increases
- **Enemy speed** increases
- **Enemy HP/damage** scales
- **New enemy types** are introduced
- **Boss fights** with unique mechanics appear at key intervals

### 7. Energy System
Play sessions are governed by an **energy/stamina system**:
- Each run costs energy points
- Energy regenerates over real time
- This encourages short, focused play sessions of 5–15 minutes

### 8. Game Over
When the player's health reaches 0, the run ends. A game over screen displays:
- Waves/stages survived
- Enemies defeated
- Swords/skills/gear earned during the run
- Option to retry (spending energy) or upgrade loadout
