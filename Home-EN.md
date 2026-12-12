<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Home) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Home-EN)

# Tinkers' Schema

**Make your own Tinkers' tools with JSON · Minecraft 1.12.2 · Forge**

</div>

> [!NOTE]
> Write a tool as JSON in `config/tinkersschema/tools/`, restart, and craft it at the Tool Station. **No coding required.**

---

## Contents

[Installation](#installation) · [Make a Tool](#make-a-tool) · [Tool Types](#tool-types) · [Abilities](#abilities) · [Field Reference](#field-reference) · [FAQ](#faq)

---

## Installation

1. Install Forge for 1.12.2 and **Tinkers' Construct 2** (required)
2. Put the mod jar in `mods/`
3. Launch once — `config/tinkersschema/tools/` is created automatically
4. Add your tool JSON and restart

> [!TIP]
> Models, textures, and language files can go in the config folder. You only need [Resource Loader](https://www.curseforge.com/minecraft/mc-mods/resource-loader) if you insist on using `.minecraft/resources/`.

---

## Make a Tool

Let's build a pickaxe/axe combo. Follow along once and you've got it.

### 1. Write the JSON

Create `pickaxe_axe.json` in `config/tinkersschema/tools/`:

```json
{
  "id": "tinkersschema:pickaxe_axe",
  "tooltype": "harvest",
  "station": "table",
  "categories": ["HARVEST"],
  "harvestToolClass": "pickaxe",
  "effectiveMaterials": ["ROCK", "WOOD", "ICE"],
  "parts": [
    { "type": "handle", "item": "tconstruct:tool_rod" },
    { "type": "head",   "item": "tconstruct:axe_head" },
    { "type": "head",   "item": "tconstruct:pick_head" }
  ],
  "guiSlots": ["top", "topright", "bottomright"]
}
```

### 2. Add the name and model

Under `config/tinkersschema/resources/assets/tinkersschema/`, create:

```
lang/zh_cn.lang                              tool name and description
models/item/tools/pickaxe_axe.tcon.json      model
textures/items/tools/pickaxe_axe/axe.png     texture (16×16 grayscale)
textures/items/tools/pickaxe_axe/pick.png
textures/items/tools/pickaxe_axe/handle.png
```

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
    "layer0": "tinkersschema:items/tools/pickaxe_axe/handle",
    "layer1": "tinkersschema:items/tools/pickaxe_axe/axe",
    "layer2": "tinkersschema:items/tools/pickaxe_axe/pick"
  }
}
```

### 3. Restart and play

The tool is now craftable at the Tool Station.

> [!WARNING]
> Changing JSON requires a **restart**. Changing textures, language, or models only needs `F3+T` in game.

> [!TIP]
> Textures are grayscale — Tinkers' colors them by part material, so one image works for every material.

---

## Tool Types

| `tooltype` | What it makes |
|---|---|
| `sword` | Melee weapons |
| `harvest` | Mining tools (optionally with area of effect) |
| `bow` | Bows |
| `thrown` | Throwing weapons that spend their own durability as ammo |
| `ammo` | Ammo for bows; cannot be thrown by hand |

---

## Abilities

Add an `abilities` block in the JSON to give a tool special effects. Omit any you don't want.

```json
"abilities": {
  "sweep":      { "radius": 1.0, "damageMultiplier": 0.33 },
  "till":       { "radius": 1 },
  "path":       { "radius": 1 },
  "rightClick": { "type": "lunge", "chargeTime": 20, "power": 1.0 },
  "shear":      {}
}
```

| Ability | Effect | Tools |
|---|---|---|
| `sweep` | Hit nearby enemies, like a broadsword | All |
| `till` | Right-click ground to make farmland | All |
| `path` | Right-click grass to make a grass path | All |
| `rightClick` | Hold right-click to charge, release to fire | `sword`, `harvest` only |
| `shear` | Right-click sheep and other shearable mobs | `sword`, `harvest` only |

### Common settings

**Sweep `sweep`**

| Field | Default | Description |
|---|---|---|
| `radius` | `1.0` | Sweep reach; `1.0` matches the broadsword |
| `damageMultiplier` | `0.0` | Damage to extra targets; `0` is a flat 1 point, like the broadsword |

**Tilling / path `till` / `path`**

| Field | Default | Description |
|---|---|---|
| `radius` | `1` | Extra blocks around the clicked one; `0` affects only that block |

> With both enabled, it takes **two right-clicks**: grass → grass path → farmland.

**Charged release `rightClick`**

| Field | Default | Description |
|---|---|---|
| `type` | — | `lunge` dash / `slam` strike / `boost` leap |
| `chargeTime` | `30` | Ticks to full charge (20 ticks = 1 second) |
| `minCharge` | `5` | Minimum ticks before the effect fires |
| `power` | `1.0` | Effect strength |
| `range` | `3.2` | Reach of `slam` |
| `cooldown` | `20` | Item cooldown ticks after release |

> `slam` damage is based on the tool's own attack, and traits and critical hits apply.

---

## Field Reference

<details>
<summary>Common fields (click to expand)</summary>

| Field | Required | Description |
|---|---|---|
| `id` | Yes | Tool ID such as `tinkersschema:my_tool`. Without a prefix, `tinkersschema` is used |
| `tooltype` | Yes | One of the five types |
| `parts` | Yes | Part list, at least one entry. `type` = slot, `item` = part ID |
| `station` | No | `table` Tool Station (default) / `forge` Tool Forge |
| `categories` | No | `WEAPON`, `HARVEST`, `TOOL`, etc. |
| `modifiers` | No | Number of modifier slots at the Tool Forge |
| `traits` | No | Trait IDs the tool starts with |
| `effectiveMaterials` | `harvest` | Mineable materials — **without this the tool mines nothing** |
| `harvestToolClass` | No | `pickaxe` / `axe` / `shovel`, etc. |
| `aoeRange` | No | Area mining `[width, height, depth]`, default `[1,1,1]` |
| `repairParts` | No | Which part repairs the tool, indexed from `0` |
| `stats` | No | Damage, durability, speed, etc. Defaults are used if omitted |

**Part `type` values**: `head`, `handle`, `extra`, `bowlimb`, `bowstring`, `arrowhead`, `arrowshaft`, `fletching`

**Common `effectiveMaterials` values**: `ROCK`, `WOOD`, `GRASS`, `DIRT`, `SAND`, `ICE`, `IRON`, `GLASS`, `LEAVES`, `CACTUS`, `CLAY`, `WEB` (case-insensitive)

</details>

<details>
<summary>Stats (click to expand)</summary>

| Field | Default | Description |
|---|---|---|
| `damagePotential` | `1.0` | Damage potential |
| `attackSpeed` | `1.6` | Attack speed |
| `knockback` | `1.0` | Knockback |
| `bonusAttack` | `0.0` | Bonus attack damage |
| `durabilityMultiplier` | `1.0` | Durability multiplier |
| `miningSpeedModifier` | `1.0` | Mining speed |
| `damageCutoff` | `15.0` | Damage cutoff |
| `drawSpeedMultiplier` | `1.0` | Draw speed (bow) |
| `baseProjectileDamage` | `0.0` | Arrow damage (bow) |
| `projectileSpeedMultiplier` | `1.0` | Arrow speed (bow) |
| `baseInaccuracy` | `0.0` | Inaccuracy (bow) |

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

`harvest` needs `effectiveMaterials`; without it there are no mineable materials. Check `harvestToolClass` too.

</details>

<details>
<summary>Sweep doesn't trigger</summary>

Sweep uses the broadsword conditions: attack cooldown ready, on ground, not sprinting, not a falling attack, and the main target must be hit.

</details>

<details>
<summary>Charged right-click does nothing on bows or thrown weapons</summary>

Those types have their own right-click actions (drawing, throwing) and don't support `rightClick`; the setting is ignored.

</details>

<details>
<summary>Both till and path are set — why does it take two clicks?</summary>

By design: the first click turns grass into a grass path, the second tills the path into farmland.

</details>

---

## License

MIT.
