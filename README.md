# Sword Hunter — Design Documentation

Design documentation and technical specification for the **Sword Hunter** game prototype — a portrait-mode hack 'n slash built with Godot 4.

🌐 **Live site:** https://digitsolu.github.io/sword-hunter-docs/
📦 **Game repo:** https://github.com/DigitSolu/game-prototype

## Stack

- [MKDocs](https://www.mkdocs.org/) — documentation generator
- [Material for MKDocs](https://squidfunk.github.io/mkdocs-material/) — theme
- GitHub Pages — hosting

## Development

```bash
# Install dependencies
pip install mkdocs mkdocs-material

# Serve locally
mkdocs serve

# Build static site
mkdocs build
```

## Structure

```
docs/
├── index.md                     # Home page
├── overview/                    # Game concept, loop, controls
├── mechanics/                   # Combat, enemies, waves, upgrades, progression
├── architecture/                # Project structure, scene tree, signals, autoloads
├── scripts/                     # Per-script reference documentation
├── assets/                      # Sprite system, characters, animations
└── development/                 # Setup guide, roadmap
```
