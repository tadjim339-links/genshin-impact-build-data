# Genshin Impact Build Data

A sample dataset of Genshin Impact character information including name, element, weapon type, and rarity.

## What's Inside

This repository contains a simple JSON file with 5 character entries:

- **Hu Tao** - Pyro / Polearm
- **Xiao** - Anemo / Polearm  
- **Ganyu** - Cryo / Bow
- **Raiden Shogun** - Electro / Polearm
- **Nahida** - Dendro / Catalyst

## Example Usage

```python
import json

with open("data/characters.json") as f:
    characters = json.load(f)

for char in characters:
    print(f"{char['name']}: {char['element']} - {char['weapon_type']}")
```

## Resources

For more detailed Genshin Impact builds and guides, visit [genshinimpactwiki.com](https://genshinimpactwiki.com).
