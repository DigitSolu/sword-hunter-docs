# ⚔️ Core Gameplay Loop

## Overview

The gameplay loop of Sword Hunter is a tight cycle of combat, survival, and upgrade selection. Each run begins at wave 1 and continues until the player's health is depleted. The loop repeats at an increasingly difficult pace, demanding smart positioning and upgrade choices.

## Step-by-Step Loop

```mermaid
flowchart TD
    A[🏁 Run Start] --> B[👾 Enemies Spawn from Top]
    B --> C{Enemy in Range?}
    C -->|Yes| D[⚔️ Auto-Attack]
    C -->|No| E[👆 Tap to Attack / Position]
    D --> F{All Enemies Dead?}
    E --> B
    F -->|No| B
    F -->|Yes| G[⬆️ Upgrade Screen: Choose 1 of 3]
    G --> H[📈 Next Wave — Harder Enemies]
    H --> B
    D --> I{Player HP ≤ 0?}
    I -->|Yes| J[💀 Game Over]
    I -->|No| F
    J --> K[🔄 Try Again]
    K --> A
```

## Detailed Breakdown

### 1. Player Positioned at Bottom of Screen
The player character starts centered at the bottom of the screen. Movement is restricted to the X axis (left/right) via horizontal drag. The player cannot move upward into the enemy zone — they must fight from the bottom third of the screen.

### 2. Enemies Spawn from Top and Descend
Enemies appear at the top edge of the screen and move downward at varying speeds. Each wave introduces more enemies and tougher compositions. A brief **2-second delay** between waves gives the player time to read the battlefield and position.

### 3. Combat — Auto-Attack and Tap-to-Attack

| Action | Trigger | Effect |
|:-------|:--------|:-------|
| Auto-attack | Enemy enters attack range (a horizontal arc in front of the player) | The hero swings automatically, dealing base damage |
| Tap-to-attack | Player taps directly on an enemy sprite | A faster, targeted strike that deals bonus damage or critical hit |
| Dash attack (planned) | Hold on the player, flick toward an enemy | Lunge forward, dealing high damage and closing distance |

### 4. Wave Completion
When all enemies on screen are defeated, the wave is cleared. A brief victory pause occurs, then the upgrade screen appears.

### 5. Upgrade Selection
The player is presented with **3 randomly chosen upgrades** from a pool of 6 types:

| Upgrade Type | Effect |
|:-------------|:-------|
| ❤️ Max Health | Increases maximum HP and heals a portion of current HP |
| ⚡ Attack Speed | Reduces auto-attack cooldown |
| 🗡️ Damage | Increases base attack damage |
| 🛡️ Defense | Reduces incoming damage per hit |
| 🏃 Move Speed | Increases horizontal drag movement speed |
| 🔥 AoE | Adds a damage splash effect to attacks |

The player selects exactly **one**. Unchosen upgrades are discarded and may reappear in future selections.

### 6. Escalating Difficulty
Each subsequent wave increases in difficulty:

- **Enemy count** increases (e.g., wave 1 = 3 enemies, wave 10 = 15+ enemies)
- **Enemy speed** increases (movement and attack speed)
- **Enemy HP/damage** scales with a difficulty multiplier
- **New enemy types** are introduced at specific wave thresholds
- **Boss fights** occur every 5 waves (wave 5, 10, 15, etc.)

### 7. Game Over
When the player's health reaches 0, the run ends. A game over screen displays:

- Waves survived
- Enemies defeated
- Upgrades collected
- Option to restart immediately

## Enemy Types

| # | Enemy | Shape | Behavior | First Appears |
|:--|:------|:------|:---------|:--------------|
| 1 | Grunt | Small circle | Moves straight down, moderate speed, low HP | Wave 1 |
| 2 | Speedy | Thin diamond | Fast movement, low HP, zigzag pattern | Wave 3 |
| 3 | Tank | Large square | Slow, high HP, high damage | Wave 5 (boss) / Wave 7 (regular) |
| 4 | Shooter | Pentagon | Stops above player, fires projectiles | Wave 10 |
| 5 | Swarmer | Tiny triangle | Moves in groups of 5–8, very fast, very low HP | Wave 15 |

## Boss Fights

Every 5th wave is a boss encounter featuring a single, powerful enemy:

- **Wave 5:** Boss Tank — Extra-large square with 3x HP, slow but devastating attacks
- **Wave 10:** Boss Shooter — Rapid-fire projectile boss with tracking shots
- **Wave 15+:** Combo Boss — Combines mechanics from multiple enemy types
