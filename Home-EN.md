<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Home) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Home-EN)

# Tinkers' Schema

**A data-driven tool registration framework for Tinkers' Construct 2 · Minecraft 1.12.2 · Forge**

</div>

Tinkers' Schema lets you define tools with **JSON files** — no Java required. Every tool it registers is a full member of the Tinkers' Construct tool system: craftable at a Tool Station or Tool Forge, repairable, modifiable, and compatible with all Tinkers' materials.

**It only adds new entries. Vanilla Tinkers' Construct content is never modified.**

---

## Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Tool Types](#tool-types)
- [Configuration Reference](#configuration-reference)
- [Abilities](#abilities)
- [Part Types](#part-types)
- [Stats](#stats)
- [GUI Slots](#gui-slots)
- [Assets](#assets)
- [Tinker Book Pages](#tinker-book-pages)
- [FAQ](#faq)
- [Compatibility](#compatibility)
- [Roadmap](#roadmap)
- [License](#license)

---

## Features

- **No code**: one JSON file defines one tool in `config/tinkersschema/tools/`
- **Five tool types**: sword, harvest tool, bow, thrown weapon, ammo
- **First-class tools**: registered tools behave like native Tinkers' tools and can be modified, repaired, and documented in the book
- **Opt-in abilities**: sweeping, tilling, path-making, charged right-click release, and shearing — all data-driven
- **Flexible assets**: models, textures, and language files can live in the config folder, a resource pack, or Resource Loader
- **Zero intrusion**: no reflection, no mixins, no changes to upstream registrations

---

## Installation

1. Install Forge for Minecraft 1.12.2
2. Install [Tinkers' Construct 2](https://www.curseforge.com/minecraft/mc-mods/tinkers-construct) (required)
3. Place the Tinkers' Schema jar in `mods/`
4. Launch once; the mod creates `config/tinkersschema/tools/`
5. Drop your JSON tool definitions into that folder and restart

> **Optional**: install [Resource Loader](https://www.curseforge.com/minecraft/mc-mods/resource-loader) only if you want to keep assets in `.minecraft/resources/` instead of the config folder. Both layouts can coexist.

---

## Quick Start

Create `my_sword.json` in `config/tinkersschema/tools/`:

```json
{
  "id": "tinkersschema:my_sword",
  "tooltype": "sword",
  "station": "table",
  "categories": ["WEAPON"],
  "parts": [
    { "type": "handle", "item": "tconstruct:tool_rod" },
    { "type": "head",   "item": "tconstruct:sword_blade" }
  ],
  "abilities": {
    "sweep": { "radius": 1.0, "damageMultiplier": 0.33 }
  }
}
```

Restart and the sword appears at the Tool Station. To give it a name and model, add resource files — see [Assets](#assets).

---

## Tool Types

| `tooltype` | Upstream base | Purpose |
|---|---|---|
| `sword` | `SwordCore` | Melee weapons |
| `harvest` | `AoeToolCore` | Harvest tools with area-of-effect mining |
| `bow` | `BowCore` | Bows |
| `thrown` | `ProjectileCore` | Throwing weapons that spend their own durability as ammo |
| `ammo` | `ProjectileCore` | Standalone ammo items consumed by launchers; cannot be thrown by hand |

---

## Configuration Reference

### Top-level fields

| Field | Required | Default | Description |
|---|---|---|---|
| `id` | Yes | — | Registry name, `namespace:tool_name`; when the namespace is omitted, `tinkersschema` is used |
| `tooltype` | Yes | — | `sword` / `harvest` / `bow` / `thrown` / `ammo` (case-insensitive) |
| `parts` | Yes | — | Ordered list of tool parts; at least one entry |
| `station` | No | `table` | `table` = Tool Station, `forge` = Tool Forge |
| `categories` | No | empty | Category array; see below |
| `modifiers` | No | upstream default | Number of modifier slots; non-negative integer |
| `traits` | No | empty | Intrinsic trait ID array |
| `traitColors` | No | default white | Trait name to color name/hex mapping |
| `guiSlots` | No | automatic | Slot position per part; see [GUI Slots](#gui-slots) |
| `repairParts` | No | `[1]` | Part indices usable for repair (0-based); out-of-range indices are dropped |
| `repairModifiers` | No | per part | Index string to repair multiplier, e.g. `{ "0": 1.5 }` |
| `effectiveMaterials` | `harvest` | empty | Mineable block material names; empty means the tool mines nothing, see [Part Types](#part-types) for the material table |
| `harvestToolClass` | No | none | Harvest tool class such as `pickaxe`, `axe`, `shovel` |
| `aoeRange` | No | `[1,1,1]` | Area-of-effect radius `[width, height, depth]` |
| `ammo` | `bow` | automatic | Ammo item ID array; defaults to vanilla arrows plus every `ammo`/`thrown` tool |
| `crosshair` | No | `SQUARE` | Crosshair style: `X`, `INVERSE`, `PLUS`, `T`, `SQUARE` |
| `projectile` | `thrown`/`ammo` | `shuriken` | Projectile entity: `shuriken`, `arrow`, `bolt` |
| `throwSpeed` | No | `2.1` | Throw launch speed |
| `cooldown` | No | `4` | Ticks between throws |
| `durabilityPerAmmo` | No | `10` | Durability consumed per shot/throw |
| `stats` | No | see below | Numeric attributes |
| `abilities` | No | none | Ability configuration; see [Abilities](#abilities) |

**Available categories**: `TOOL`, `WEAPON`, `HARVEST`, `AOE`, `LAUNCHER`, `PROJECTILE`, `NO_MELEE` (case-insensitive; invalid values are ignored).

---

## Abilities

Abilities are opt-in: adding a block enables it. All abilities apply only to this mod's own tool instances and add no overhead to vanilla or other Tinkers' content.

### sweep

Available on `sword`, `harvest`, `bow`, `thrown`, and `ammo`. Uses the Tinkers' Construct broadsword preconditions: recovered attack cooldown, grounded, not sprinting, not a falling attack, and enough swing movement. The attacker, main target, and same-team entities are excluded, and entities farther than 3 blocks are unaffected. Extra targets do not apply traits and cost no extra durability.

| Field | Default | Description |
|---|---|---|
| `radius` | `1.0` | Horizontal expansion of the main target's bounding box, capped at `8.0`; vertical expansion stays at `0.25`. `1.0` matches the broadsword exactly |
| `damageMultiplier` | `0.0` | `0.0` deals a flat 1 point of damage, as the broadsword does; values above `0` deal that fraction of the main hit, capped at `1.0` |

### till / path — tilling / path-making

Available on every tool type. Right-clicking a block with `till` converts dirt/grass/grass path into farmland; `path` converts grass into a grass path. Block conversion is delegated to the vanilla iron hoe and iron shovel, so other mods' hoe and shovel hooks still apply. Success fires Tinkers' Construct's `OnMattockHoe` / `OnShovelMakePath` events and costs one durability.

| Field | Default | Description |
|---|---|---|
| `radius` | `1` | Extra blocks converted around the clicked block, capped at `4`; `0` converts only the clicked block |

> With both abilities configured, conversion takes **two right-clicks**: the first turns grass into a grass path, the second tills that path into farmland. Each conversion costs one durability.

### rightClick — charged release

Available on `sword` and `harvest` only. `bow`, `thrown`, and `ammo` already own their right-click behavior and silently ignore this configuration. Hold right-click to charge, release to fire.

- `lunge`: dash forward
- `slam`: raytraces an entity in front; damage scales with the tool's actual attack and goes through the full trait chain (critical hits, trait damage modifiers, and hit effects all apply), costing one durability and using no attack-speed attribute modifiers
- `boost`: leap forward while grounded

| Field | Default | Description |
|---|---|---|
| `type` | — | `lunge` / `slam` / `boost`; any other value leaves the ability off |
| `chargeTime` | `30` | Ticks for a full charge, capped at `72000` |
| `minCharge` | `5` | Ticks needed before the effect fires, capped at `chargeTime` |
| `power` | `1.0` | Effect strength multiplier, capped at `10.0` |
| `range` | `3.2` | Reach of the `slam` raytrace, capped at `16.0` |
| `cooldown` | `20` | Item cooldown ticks after release, capped at `600` |

### shear

Available on `sword` and `harvest` only. Right-click an `IShearable` entity such as a sheep to collect its drops, using the tool's fortune level and costing one durability, with swing and particle feedback.

```json
"abilities": {
  "sweep": { "radius": 1.0, "damageMultiplier": 0.33 },
  "till": { "radius": 1 },
  "path": { "radius": 1 },
  "rightClick": { "type": "lunge", "chargeTime": 20, "power": 1.0 },
  "shear": {}
}
```

---

## Part Types

Each `parts` entry's `type` determines which material stat slots the part supplies; `item` must be a registered Tinkers' tool part ID.

| `type` | Expanded stat slots |
|---|---|
| `head` | `head` |
| `handle` | `handle` |
| `extra` | `extra` |
| `bowlimb` | `bow`, `head` |
| `bowstring` | `bowstring` |
| `arrowhead` | `head`, `projectile` |
| `arrowshaft` | `shaft` |
| `fletching` | `fletching` |

`type` also accepts a raw stat slot name or a comma-separated combination such as `"head,extra"`. Unknown names are used verbatim as stat slot IDs.

**Valid names for `effectiveMaterials`** (case-insensitive):

`AIR`, `GRASS`, `GROUND`, `WOOD`, `ROCK`, `IRON`, `ANVIL`, `WATER`, `LAVA`, `LEAVES`, `PLANTS`, `VINE`, `SPONGE`, `CLOTH`, `FIRE`, `SAND`, `CIRCUITS`, `CARPET`, `GLASS`, `REDSTONE_LIGHT`, `TNT`, `CORAL`, `ICE`, `PACKED_ICE`, `SNOW`, `CRAFTED_SNOW`, `CACTUS`, `CLAY`, `GOURD`, `DRAGON_EGG`, `PORTAL`, `CAKE`, `WEB`, `PISTON`, `BARRIER`, `STRUCTURE_VOID`

---

## Stats

All fields have sensible defaults; override only what you need.

| Field | Default | Description |
|---|---|---|
| `damagePotential` | `1.0` | Damage potential |
| `attackSpeed` | `1.6` | Attack speed |
| `knockback` | `1.0` | Knockback |
| `bonusAttack` | `0.0` | Bonus attack damage |
| `attackMultiplier` | `1.0` | Attack multiplier |
| `durabilityMultiplier` | `1.0` | Durability multiplier |
| `repairModifier` | `1.0` | Default repair modifier |
| `miningSpeedModifier` | `1.0` | Mining speed modifier |
| `damageCutoff` | `15.0` | Damage cutoff |
| `drawSpeedMultiplier` | `1.0` | Draw speed multiplier (`bow`) |
| `rangeMultiplier` | `1.0` | Range multiplier (`bow`) |
| `bonusDamageMultiplier` | `1.0` | Bonus damage multiplier (`bow`) |
| `baseProjectileDamage` | `0.0` | Base projectile damage (`bow`) |
| `projectileDamageModifier` | `1.0` | Projectile damage modifier (`bow`) |
| `baseInaccuracy` | `0.0` | Base inaccuracy (`bow`) |
| `projectileSpeedMultiplier` | `1.0` | Projectile speed multiplier (`bow`) |
| `drawMoveSpeed` | unset | Movement speed modifier while drawing; applied only when set |

---

## GUI Slots

`guiSlots` maps position by position to each part. Presets: `topleft`, `top`, `topright`, `left`, `center`, `middle`, `right`, `bottomleft`, `bottom`, `bottomright`; you can also write `"x,y"` coordinates such as `"14,60"`. Unconfigured or invalid entries fall back to automatic layout.

---

## Assets

Paths below are relative to a namespace root. The client mounts `config/tinkersschema/resources/` as a resource pack, so the namespace lives at `config/tinkersschema/resources/assets/<namespace>/`. A normal resource pack and Resource Loader's `resources/<namespace>/` layout keep working unchanged. The namespace is the one in the tool's `id`, so `tinkersschema:pickaxe_axe` reads from `assets/tinkersschema/`.

The folder is mounted when the game starts and is optional: without it the mod asks for nothing and assets come from packs as before. Add it before launching, or restart after you create it.

```
config/tinkersschema/resources/assets/<namespace>/
├── lang/<locale>.lang                     tool name and description
├── models/item/tools/<name>.tcon.json     layered tool model
├── models/item/tools/<name>.mod.json      modifier overlay map (optional)
└── textures/items/tools/<name>/<layer>.png  grayscale textures (16×16)
```

Translation keys are derived from the tool ID: `item.<namespace>.<name>.name` and `item.<namespace>.<name>.desc`.

Textures are grayscale; Tinkers' Construct applies material colors at render time.

### Modifier Overlays

Tinkers' Construct indexes its own modifier textures by tool name, and those tables only list built-in tools, so a custom tool name never matches them. A `.mod.json` beside the tool model supplies the mapping — for `pickaxe_axe` that is `pickaxe_axe.mod.json`:

```json
{
  "textures": {
    "sharpness": "tconstruct:items/pickaxe/mod_sharpness",
    "diamond": "tconstruct:items/pickaxe/mod_diamond"
  }
}
```

Keys are modifier identifiers; values are overlay textures drawn on top of the tool model. Reuse the textures of the vanilla tool the model is based on to keep the UV layout aligned. Modifiers absent from the map render without an overlay, and the file is only read while the tool model bakes.

---

## Tinker Book Pages

Place book pages under `assets/<namespace>/book/`; the mod registers a book repository automatically when tools are present. Layout:

```
assets/tinkersschema/book/
├── index.json
├── sections/tools.json
└── <lang>/tools/<tool_name>.json
```

`index.json` points to sections, `sections/tools.json` lists tool pages, and `<lang>/tools/<name>.json` is the tool page in Tinkers' Construct's book format. `<lang>` values include `en_us` and `zh_cn`.

---

## FAQ

**Why does my tool have no name / show as a purple-black block?**
Resource files are missing. Add `.tcon.json`, textures, and a `.lang` file as described in [Assets](#assets), then restart.

**Why can't my harvest tool mine anything?**
`harvest` requires `effectiveMaterials`; without it the mineable material set is empty. Also check that `harvestToolClass` matches your part attributes.

**Why doesn't sweeping trigger?**
Sweeping uses the broadsword preconditions: recovered cooldown, grounded, not sprinting, not a falling attack, and enough swing movement. The main target hit must succeed.

**Why does charged right-click do nothing on bows or thrown weapons?**
Those types already own their right-click behavior (drawing, throwing) and intentionally ignore `rightClick`; the configuration is silently skipped. Supported types are `sword` and `harvest` only.

**Why does configuring both till and path change grass to a grass path on the first click only?**
By design: the first click turns grass into a grass path, and the second tills that path into farmland.

**Can enchantments or traits affect slam damage?**
Yes. `slam` runs the full trait chain: critical hits, trait damage modifiers, hit effects, and after-hit effects all apply.

---

## Compatibility

- **Required**: Tinkers' Construct 2 (1.12.2)
- **Optional**: Resource Loader (only when assets are kept in `.minecraft/resources/`)
- Compatible with other mods' hoe and shovel hooks (conversion delegates to the vanilla iron hoe and shovel)
- Compatible with `IShearable` entities, including those registered by other mods
- Does not modify vanilla Tinkers' tools or content and registers no global event listeners

---

## Roadmap

- Next: register custom tool parts from JSON; currently only vanilla Tinkers' parts can be used
- Armor is not planned: Tinkers' Construct has no armor system on 1.12.2

---

## License

MIT (mod code). The ForgeDevEnv template by CleanroomMC retains its own MIT license.
