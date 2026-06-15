# Sword Hunter — Design Documentation

Welcome to the **Sword Hunter** design documentation. Sword Hunter is a portrait-mode hack 'n slash mobile game inspired by the original *Sword Hunter* by Potato Play, rebuilt in Godot 4.3+. The player stands at the bottom of the screen and battles waves of enemies that descend from the top, using procedural colored shapes for all visual assets.

## Table of Contents

| Icon | Section | Description |
|:----:|:--------|:------------|
| 🎮 | [Game Overview](overview/concept.md) | Concept, vision, target audience, and design goals |
| ⚔️ | [Mechanics](overview/gameplay-loop.md) | Core gameplay loop, wave system, and combat flow |
| 🏗️ | [Architecture](overview/controls.md) | Controls, input scheme, and touch interactions |
| 📜 | Scripts | *(In progress)* Godot GDScript architecture reference |
| 🎨 | Assets | *(In progress)* Procedural shape generation and asset pipeline |
| 💻 | Development | *(In progress)* Build setup, tools, and workflow |

## Quick Summary

- **Genre:** Portrait-mode hack 'n slash / action RPG
- **Engine:** Godot 4.3+
- **Platform:** Mobile (Android / iOS)
- **Combat:** Auto-attack + tap-to-attack, wave-based
- **Progression:** Rogue-lite upgrade selection between waves
- **Enemies:** 5 types, boss fights every 5 waves
- **Upgrades:** 6 types, choose 1 of 3 after each wave
- **Visual Style:** Procedural colored shapes (no external art assets)

---

*Game repository: [Sword Hunter](https://github.com/nousresearch/sword-hunter)*
