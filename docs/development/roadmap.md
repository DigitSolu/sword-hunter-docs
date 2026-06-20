# Future Roadmap

This document outlines the planned development trajectory for Sword Hunter beyond the current prototype phase, based on research into the original **Sword Hunter by Potato Play**.

## ✅ Done (Prototype)

| Feature | Status |
|:--------|:-------|
| Portrait-mode display (1080×1920) | ✅ |
| Touch gesture recognition (tap=attack, swipe=dash, drag=move) | ✅ |
| Player movement (horizontal) | ✅ |
| Basic attack with cooldown | ✅ |
| Dash with invincibility | ✅ |
| 5 enemy types (Grunt, Speedy, Tank, Bomber, Boss) | ✅ |
| Wave spawning system | ✅ |
| In-run upgrades (6 types) | ✅ |
| Screen shake | ✅ |
| HP bars | ✅ |
| Runtime SpriteFrames animations | ✅ |
| Game over + restart flow | ✅ |
| High score persistence | ✅ |
| Project input map cleanup | ✅ |

## Phase 1: Full Original Game Systems

The original Sword Hunter by Potato Play has several progression systems not yet in the prototype:

### 1. Swords with Ultimate Powers 🗡️

| Task | Details |
|:-----|:--------|
| **Multiple sword types** | Design and implement 6+ sword archetypes (Blazing Blade, Frost Fang, Thunder Edge, Shadow Reaper, Life Stealer, Whirlwind) |
| **Ultimate power system** | Each sword has an active ultimate ability with cooldown/gauge. Effects: AoE fire burst, freeze, lightning strike, invisibility, heal, spin attack |
| **Rarity tiers** | Common → Rare → Epic → Legendary, each tier boosts stats and may add effects |
| **Sword acquisition** | Enemy drops, boss rewards, stage completion |
| **Sword switching UI** | UI to view and equip swords between runs |

See [Swords & Weapons](../mechanics/swords.md) for detailed archetypes.

### 2. Skills System ✨

| Task | Details |
|:-----|:--------|
| **Active skills** | Collectible abilities with diverse combat effects |
| **Skill combination** | Skills can combine for synergies (e.g., fire + wind = firestorm) |
| **Skill slots** | Equip a limited number before each run |
| **Acquisition** | Enemy drops, chests, stage rewards |

### 3. Gear Sets 🛡️

| Task | Details |
|:-----|:--------|
| **Equipment slots** | Armor, accessories with individual stats |
| **Set bonuses** | Matching items grant bonus effects |
| **Gear upgrade** | Upgrade gear to improve base stats |
| **Acquisition** | Stage rewards, boss drops, shop |

### 4. Talent System 🌟

| Task | Details |
|:-----|:--------|
| **Talent tree** | Permanent passive traits that persist across runs |
| **Talent points** | Earned through play and stage completion |
| **Stat improvements** | HP, damage, speed, etc. |
| **Unique traits** | Special abilities like starting with a rare sword, bonus energy, etc. |

### 5. Energy System ⚡

| Task | Details |
|:-----|:--------|
| **Stamina/energy** | Each run costs energy points |
| **Regeneration** | Energy regenerates over real time (e.g., 1 energy per 5 min) |
| **UI display** | Show current energy, max, and regen timer |
| **Session design** | Encourages short, focused play sessions (5-15 min) |

### 6. Multiple Stages/Locations 🏙️

| Task | Details |
|:-----|:--------|
| **Stage map** | A hub/stage selection screen instead of infinite wave mode |
| **Themed locations** | Different visual themes per stage (town, forest, factory, etc.) |
| **Stage-specific enemies** | New enemy types per location |
| **Progression gates** | Unlock next stage by clearing current one |

## Phase 2: Production Artwork

The prototype uses procedural colored shapes and placeholder spritesheets. The first priority is replacing these with original sprite art.

| Asset | Current State | Target |
|:------|:--------------|:-------|
| Player character | Placeholder frames in `assets/characters/player/` | Original hero sprite with sword, full animation set |
| Enemy types (5) | Placeholder frames in `assets/characters/enemy_1/` – `enemy_5/` | Unique enemy designs matching grunt, speedy, tank, bomber, boss archetypes |
| Swords/weapons | Not implemented | Separate sword sprites/effects for each archetype |
| UI elements | Placeholder shapes (hearts, buttons) | Themed UI with icons, borders, and health bar styling |
| Background | `ColorRect` fill | Parallax layered background with varying themes per stage |
| Particles | Basic `GPUParticles2D` slash effect | Hit sparks, death bursts, sword ultimate effects, wave transition effects |
| Floor line | `ColorRect` | Decorated ground texture per stage location |

**Impact on code:** The animation system already supports runtime SpriteFrames. Replacing frame PNGs with new art requires zero code changes — only asset file swaps.

## Phase 3: Sound and Music

| Feature | Details |
|:--------|:--------|
| **SFX — Player attacks** | Slash whoosh, hit impact, critical hit ping |
| **SFX — Dash** | Whoosh sound with invincibility shimmer |
| **SFX — Sword ultimates** | Unique sound per sword ultimate power |
| **SFX — Enemy actions** | Spawn sound, death cry, attack wind-up, damage grunt |
| **SFX — UI** | Stage start fanfare, upgrade select confirm, button click |
| **SFX — Game state** | Game over sting, victory chime, boss warning alarm |
| **Music** | Stage-appropriate tracks for different locations |

**Implementation approach:** Use Godot's `AudioStreamPlayer2D` for positional enemy sounds and `AudioStreamPlayer` for UI/music. A new autoload `audio_manager.gd` would handle bus routing, volume control, and crossfade transitions.

## Phase 4: Additional Enemy Types

The original game has more enemy variety than the current 5 archetypes.

| Planned Enemy | Behavior | Est. Stage Introduction |
|:--------------|:---------|:------------------------|
| **Archer** | Stops at mid-range, fires projectile at player | Town outskirts |
| **Healer** | Stays behind other enemies, heals nearby allies | Alleyways |
| **Shielder** | Front-facing damage reduction, must be flanked | Stronghold |
| **Ghost** | Phases through other enemies, random movement pattern | Abandoned district |
| **Elite variants** | Each normal type gets a tougher, named variant | All stages |

Each new enemy type requires:
1. A new `Constants.EnemyType` enum value.
2. Stat constants in `constants.gd` (HP, speed, damage, score).
3. A branch in the spawner's type selection algorithm.
4. Behavior logic in `enemy.gd` for unique attack patterns.

## Phase 5: Mobile Build and Deployment

| Task | Details |
|:-----|:--------|
| **Android export** | Configure export template, set package name, version, permissions |
| **iOS export** | Configure export template, signing, device requirements |
| **Touch optimization** | Tune drag sensitivity, dead zones, gesture recognition thresholds |
| **Performance profiling** | Test on low-end devices, optimize draw calls and particle counts |
| **Screen adaptation** | Handle notch displays, safe areas, different aspect ratios |

**Export settings reference:**
```gdscript
window/size/viewport_width=1080
window/size/viewport_height=1920
window/handheld/orientation=1  # Portrait
renderer/rendering_method.mobile="mobile"
```

## Phase 6: Full Release

| Milestone | Description |
|:----------|:------------|
| **Beta** | Closed testing with 10–20 players, bug reporting, balance feedback |
| **Soft launch** | Limited regional release for analytics |
| **Full launch** | Worldwide release on Google Play and Apple App Store |
| **Post-launch** | New swords, enemy types, boss variants, seasonal events, leaderboards |

## Non-Priority / Deferred

- **Multiplayer** — The game is designed as a single-player experience
- **Controller support** — Low priority for a mobile-first title
- **Localization** — Not needed until release planning matures
