# Future Roadmap

This document outlines the planned development trajectory for Sword Hunter beyond the current prototype phase.

## Phase 1: Production Artwork

The prototype uses procedural colored shapes and placeholder spritesheets. The first priority is replacing these with original sprite art.

| Asset | Current State | Target |
|:------|:--------------|:-------|
| Player character | Placeholder frames in `assets/characters/player/` | Original hero sprite with sword, full animation set |
| Enemy types (5) | Placeholder frames in `assets/characters/enemy_1/` – `enemy_5/` | Unique enemy designs matching grunt, speedy, tank, bomber, boss archetypes |
| UI elements | Placeholder shapes (hearts, buttons) | Themed UI with icons, borders, and health bar styling |
| Background | `ColorRect` fill | Parallax layered background (sky, city, horizon) |
| Particles | Basic `GPUParticles2D` slash effect | Hit sparks, death bursts, upgrade glow, wave transition effects |
| Floor line | `ColorRect` | Decorated ground texture |

**Impact on code:** The animation system already supports runtime SpriteFrames. Replacing frame PNGs with new art requires zero code changes — only asset file swaps.

## Phase 2: Sound and Music

The prototype has no audio. Implementing a full audio pipeline is the next priority.

| Feature | Details |
|:--------|:--------|
| **SFX — Player attacks** | Slash whoosh, hit impact, critical hit ping |
| **SFX — Enemy actions** | Spawn sound, death cry, attack wind-up, damage grunt |
| **SFX — UI** | Wave start fanfare, upgrade select confirm, button click |
| **SFX — Game state** | Game over sting, victory chime, boss warning alarm |
| **Music — Calm** | Ambient track during early waves (1–4, relaxed pace) |
| **Music — Battle** | Intensified track during later waves and boss fights |
| **Music — Menu** | Title screen / game over theme |

**Implementation approach:** Use Godot's `AudioStreamPlayer2D` for positional enemy sounds and `AudioStreamPlayer` for UI/music. A new autoload `audio_manager.gd` would handle bus routing, volume control, and crossfade transitions.

## Phase 3: Additional Enemy Types

The current prototype has 5 enemy types. More variety would improve replayability.

| Planned Enemy | Behavior | Est. Wave Introduction |
|:--------------|:---------|:----------------------|
| **Archer** | Stops at mid-range, fires projectile at player | Wave 4 |
| **Healer** | Stays behind other enemies, heals nearby allies | Wave 7 |
| **Shielder** | Front-facing damage reduction, must be flanked | Wave 9 |
| **Ghost** | Phases through other enemies, random movement pattern | Wave 12 |
| **Swarmer** | Spawns in groups of 5+, very fast, very low HP | Wave 15 |

Each new enemy type requires:

1. A new `Constants.EnemyType` enum value.
2. Stat constants in `constants.gd` (HP, speed, damage, score).
3. A new character sprite directory (`enemy_6`, `enemy_7`, etc.) with 22 frames.
4. A branch in the spawner's type selection algorithm.
5. Behavior logic in `enemy.gd` (or a new enemy variant script).

## Phase 4: Mobile Build and Deployment

The prototype is configured for mobile (1080×1920 portrait, Mobile renderer) but has not been exported or tested on a physical device.

| Task | Details |
|:-----|:--------|
| **Android export** | Configure export template, set package name, version, permissions |
| **iOS export** | Configure export template, signing, device requirements |
| **Touch optimization** | Tune drag sensitivity, dead zones, tap-to-attack responsiveness |
| **Performance profiling** | Test on low-end devices, optimize draw calls and particle counts |
| **Screen adaptation** | Handle notch displays, safe areas, and different aspect ratios |

**Export settings reference:** The relevant project settings are already configured:

```gdscript
window/size/viewport_width=1080
window/size/viewport_height=1920
window/handheld/orientation=1  # Portrait
renderer/rendering_method.mobile="mobile"
```

## Phase 5: Full Release

| Milestone | Description |
|:----------|:------------|
| **Beta** | Closed testing with 10–20 players, bug reporting, balance feedback |
| **Soft launch** | Limited regional release (e.g., Canada, Philippines) for analytics |
| **Full launch** | Worldwide release on Google Play and Apple App Store |
| **Post-launch** | New enemy types, boss variants, seasonal events, leaderboards |

## Non-Priority / Deferred

These features are not currently planned but may be considered:

- **Multiplayer** — The game is designed as a single-player experience
- **Ad monetization** — Not considered for the prototype; would need design discussion
- **IAP / premium currency** — Deferred until core gameplay is finalized
- **Controller support** — Low priority for a mobile-first title
- **Localization** — Not needed until release planning matures
