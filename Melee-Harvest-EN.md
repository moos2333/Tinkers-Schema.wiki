<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Melee-Harvest) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Melee-Harvest-EN)

# Melee & Harvest Tools

[← Overview](./Home-EN) · [Ranged & Ammo →](./Ranged-Ammo-EN) · [Abilities →](./Abilities-EN)

</div>

This section covers `sword` (melee weapons) and `harvest` (mining tools). Shared fields are in the [Overview](./Home-EN).

---

## sword — Melee Weapons

Use `head` and `handle` parts for swords, war clubs, spears, and similar weapons.

### Example: War Club

```json
{
  "id": "tinkersschema:war_club",
  "tooltype": "sword",
  "station": "table",
  "categories": ["WEAPON"],
  "traits": ["splintering"],
  "traitColors": { "splintering": "yellow" },
  "repairParts": [1, 2],
  "parts": [
    { "type": "handle", "item": "tconstruct:tool_rod" },
    { "type": "head",   "item": "tconstruct:bow_limb" },
    { "type": "head",   "item": "tconstruct:bow_limb" }
  ],
  "guiSlots": ["center", "topright", "bottomleft"]
}
```

---

## harvest — Mining Tools

Make pickaxes, axes, shovels, or combinations.

> [!IMPORTANT]
> `harvest` **must set `effectiveMaterials`**, or the tool will mine nothing.

### Example: Pickaxe-Axe

```json
{
  "id": "tinkersschema:pickaxe_axe",
  "tooltype": "harvest",
  "station": "table",
  "categories": ["HARVEST"],
  "harvestToolClass": "pickaxe",
  "effectiveMaterials": ["ROCK", "ICE", "PACKED_ICE", "PISTON", "WOOD", "GOURD"],
  "repairParts": [1, 2],
  "parts": [
    { "type": "handle", "item": "tconstruct:tool_rod" },
    { "type": "head",   "item": "tconstruct:axe_head" },
    { "type": "head",   "item": "tconstruct:pick_head" }
  ],
  "guiSlots": ["14,60", "top", "50,48"]
}
```

### Type-specific fields

| Field | Default | Description |
|---|---|---|
| `effectiveMaterials` | empty | Mineable block materials, see below |
| `harvestToolClass` | none | `pickaxe` / `axe` / `shovel`, etc. |
| `aoeRange` | `[1,1,1]` | Area mining `[width, height, depth]` |

<details>
<summary>Common material values (click to expand)</summary>

`ROCK`, `WOOD`, `GRASS`, `DIRT`, `SAND`, `ICE`, `PACKED_ICE`, `IRON`, `ANVIL`, `GLASS`, `LEAVES`, `PLANTS`, `CACTUS`, `CLAY`, `GOURD`, `WEB`, `PISTON`, `SNOW`, `TNT`

Case-insensitive. Unknown values are ignored and logged.

</details>

---

## Name and Model

Under `config/tinkersschema/resources/assets/tinkersschema/`:

`lang/zh_cn.lang`:

```properties
item.tinkersschema.pickaxe_axe.name=镐尖斧
item.tinkersschema.pickaxe_axe.desc=兼具镐与斧的挖掘工具。\n挖掘较慢，耐久更高。
```

`models/item/tools/pickaxe_axe.tcon.json`:

```json
{
  "loader": "tconstruct:tool",
  "parent": "forge:item/default",
  "textures": {
    "layer0": "tconstruct:items/pickaxe/handle",
    "layer1": "tinkersschema:items/tools/pickaxe_axe/axe",
    "layer2": "tinkersschema:items/tools/pickaxe_axe/pick",
    "broken1": "tinkersschema:items/tools/pickaxe_axe/axe_broken"
  }
}
```

Put textures in `textures/items/tools/pickaxe_axe/` with the filenames used in `textures` (16×16 grayscale images).

> [!TIP]
> `broken1` is the texture shown when the tool is nearly broken; it's optional. Textures are grayscale — Tinkers' colors them by material.

### Modifier Overlays

Custom tool names don't match Tinkers' built-in modifier texture table. Add a `.mod.json` beside the model:

```json
{
  "textures": {
    "sharpness": "tconstruct:items/pickaxe/mod_sharpness",
    "diamond": "tconstruct:items/pickaxe/mod_diamond"
  }
}
```

Keys are modifier IDs; values are overlay textures from the vanilla tool your model is based on, keeping the UV layout aligned.

---

## Abilities

`sword` and `harvest` support all five abilities, including `rightClick` charged release and `shear`, which other tool types don't have. See [Abilities](./Abilities-EN).
