# Genshin Impact Build Data

A comprehensive reference for Genshin Impact character builds, weapon stats, artifact sets, and team compositions.

## Overview

This repository contains structured data and guides for Genshin Impact players looking to optimize their builds. For the latest guides, tier lists, and detailed build recommendations, visit [Genshin Impact Wiki](https://genshinimpactwiki.com).

## What's Covered

- **Character Build Guides** – recommended artifacts, weapons, and talent priority for every playable character.
- **Material Calculation Sheets** – daily and weekly farming routes to level characters and weapons efficiently.
- **Weapon & Artifact Statistics** – base attack, substats, and optimal main-stat choices.
- **Team Composition Tips** – elemental reaction mechanics and synergy guides.

## Quick Start

```python
# Example: load character data
import json

with open("data/characters.json") as f:
    characters = json.load(f)

for char in characters:
    print(f"{char['name']}: {char['element']} - {char['weapon_type']}")
```

## Resources

For up-to-date build guides, material calculators, and team composition advice, check out [genshinimpactwiki.com](https://genshinimpactwiki.com).

---

*Last updated: December 2026. Data reflects the current Genshin Impact version.*
