<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Home) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Home-EN)

# Tinkers' Schema

**Make your own Tinkers' tools with JSON · Minecraft 1.12.2 · Forge**

</div>

> [!NOTE]
> Write a tool as JSON in `config/tinkersschema/tools/`, restart, and craft it at the Tool Station. **No coding required.**

## Sections

| Section | Covers |
|---|---|
| **Overview** (this page) | Installation, file layout, basic concepts, shared fields |
| [Melee & Harvest Tools](./Melee-Harvest-EN) | Swords, pickaxe-axes: `sword`, `harvest` |
| [Ranged & Ammo Tools](./Ranged-Ammo-EN) | Bows, thrown weapons, arrows: `bow`, `thrown`, `ammo` |
| [Abilities](./Abilities-EN) | Sweeping, tilling, charged release, shearing, and more |

---

## Installation

1. Install Forge for 1.12.2 and **Tinkers' Construct 2** (required)
2. Put the mod jar in `mods/`
3. Launch once — the config directory is created automatically
4. Place your files as shown below and restart

> [!TIP]
> Models, textures, and language files can go in the config folder. You only need [Resource Loader](https://www.curseforge.com/minecraft/mc-mods/resource-loader) if you insist on using `.minecraft/resources/`.

---

## File Layout

```
.minecraft/
├── config/tinkersschema/
│   ├── tools/                          tool JSON files
│   │   └── <tool_name>.json
│   └── resources/assets/<namespace>/  resources
│       ├── lang/
│       │   ├── zh_cn.lang
│       │   └── en_us.lang
│       ├── models/item/tools/
│       │   └── <tool_name>.tcon.json
│       └── textures/items/tools/<tool_name>/
│           └── <layer>.png
└── resources/<namespace>/              (optional, Resource Loader layout)
```

The **namespace** comes from the tool's `id`: `tinkersschema:pickaxe_axe` reads from `assets/tinkersschema/`.

> [!WARNING]
> Changing JSON requires a **restart**. Changing textures, language, or models only needs `F3+T` in game.

---

## Basic Concepts

| Concept | Description |
|---|---|
| **Part** | A component of the tool, such as a handle or pick head. Reference existing Tinkers' part IDs; you don't create new ones |
| **Material** | The material chosen for a part at the Tool Station; determines stats and color |
| **Trait** | A passive effect from a material or written on the tool with `traits` |
| **Modifier** | An effect added at the Tool Forge; the count is set by `modifiers` |
| **Station / Forge** | `station: "table"` is the basic station; `"forge"` adds modifier slots |

---

## Shared Fields

Every tool uses these. Type-specific fields are in the other sections.

<details>
<summary>Shared fields (click to expand)</summary>

| Field | Required | Description |
|---|---|---|
| `id` | Yes | Tool ID such as `tinkersschema:my_tool`. Without a prefix, `tinkersschema` is used |
| `tooltype` | Yes | `sword`, `harvest`, `bow`, `thrown`, `ammo` |
| `parts` | Yes | Part list, at least one entry. Each has `type` (slot) and `item` (part ID) |
| `station` | No | `table` Tool Station (default) / `forge` Tool Forge |
| `categories` | No | `WEAPON`, `HARVEST`, `TOOL`, `NO_MELEE`, `PROJECTILE`, etc. |
| `modifiers` | No | Number of modifier slots at the Tool Forge |
| `traits` | No | Trait IDs the tool starts with |
| `traitColors` | No | Trait color, e.g. `{ "sharp": "red" }` |
| `repairParts` | No | Which part repairs the tool, indexed from `0` |
| `repairModifiers` | No | e.g. `{ "1": 1.5 }` |
| `guiSlots` | No | Part positions in the crafting GUI |
| `stats` | No | Numeric attributes; defaults are used if omitted |
| `abilities` | No | Special effects; see [Abilities](./Abilities-EN) |

</details>

<details>
<summary>Part slot types (click to expand)</summary>

| `type` | Use |
|---|---|
| `head` | General head/blade |
| `handle` | Handle |
| `extra` | Extra binding or decoration |
| `bowlimb` | Bow limb |
| `bowstring` | Bowstring |
| `arrowhead` | Arrowhead |
| `arrowshaft` | Arrow shaft |
| `fletching` | Fletching |

</details>

<details>
<summary>GUI slots (click to expand)</summary>

Positions map in order to each part. Presets: `topleft`, `top`, `topright`, `left`, `center`, `middle`, `right`, `bottomleft`, `bottom`, `bottomright`; you can also write `"x,y"` coordinates such as `"14,60"`. Omitted entries are laid out automatically.

</details>

---

## Stats

<details>
<summary>Common stats (click to expand)</summary>

| Field | Default | Description |
|---|---|---|
| `damagePotential` | `1.0` | Damage potential |
| `attackSpeed` | `1.6` | Attack speed |
| `knockback` | `1.0` | Knockback |
| `bonusAttack` | `0.0` | Bonus attack damage |
| `attackMultiplier` | `1.0` | Attack multiplier |
| `durabilityMultiplier` | `1.0` | Durability multiplier |
| `repairModifier` | `1.0` | Repair modifier |
| `miningSpeedModifier` | `1.0` | Mining speed |
| `damageCutoff` | `15.0` | Damage cutoff |

Ranged tools have additional stats; see [Ranged & Ammo](./Ranged-Ammo-EN).

</details>

---

## Tinker Book

To show your tool in the Tinkers' book, place these under `assets/<namespace>/book/`:

```
book/index.json
book/sections/tools.json
book/zh_cn/tools/<tool_name>.json
```

Use the standard Tinkers' Construct book page format.

---

## FAQ

<details>
<summary>Tool shows as a purple-black block / has no name</summary>

Resource files are missing. Add `.tcon.json`, textures, and `.lang`, then press `F3+T`.

</details>

<details>
<summary>Mining tool won't mine anything</summary>

`harvest` needs `effectiveMaterials`; without it there are no mineable materials. Check `harvestToolClass` too. See [Melee & Harvest](./Melee-Harvest-EN).

</details>

<details>
<summary>Changed the JSON but nothing happened in game</summary>

Tool JSON is only read at startup; you must restart.

</details>

---

## License

MIT.
