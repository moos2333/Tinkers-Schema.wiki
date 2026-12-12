<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Abilities) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Abilities-EN)

# Abilities

[← Overview](./Home-EN) · [Melee & Harvest →](./Melee-Harvest-EN) · [Ranged & Ammo →](./Ranged-Ammo-EN)

</div>

Add an `abilities` block to a tool's JSON to give it special effects. Omit any you don't want.

```json
"abilities": {
  "sweep":      { "radius": 1.0, "damageMultiplier": 0.33 },
  "till":       { "radius": 1 },
  "path":       { "radius": 1 },
  "rightClick": { "type": "lunge", "chargeTime": 20, "power": 1.0 },
  "shear":      {}
}
```

---

## Availability

| Ability | `sword` | `harvest` | `bow` | `thrown` | `ammo` |
|---|:---:|:---:|:---:|:---:|:---:|
| `sweep` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `till` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `path` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rightClick` | ✅ | ✅ | — | — | — |
| `shear` | ✅ | ✅ | — | — | — |

> [!NOTE]
> Bows and thrown weapons have their own right-click actions. Setting `rightClick` on them is ignored — no error, just no effect.

---

## sweep

Hits nearby enemies as you attack, like a broadsword. Requires: attack cooldown ready, on the ground, not sprinting, not a falling attack, and the main target must be hit.

| Field | Default | Description |
|---|---|---|
| `radius` | `1.0` | Sweep reach; `1.0` matches the broadsword |
| `damageMultiplier` | `0.0` | Damage to extra targets; `0` is a flat 1 point, like the broadsword |

---

## till / path

Right-click the ground to change blocks:

- `till`: dirt, grass, grass path → farmland
- `path`: grass → grass path

| Field | Default | Description |
|---|---|---|
| `radius` | `1` | Extra blocks around the clicked one; `0` affects only that block |

> [!NOTE]
> With both enabled, it takes **two right-clicks**: grass → grass path → farmland. Each conversion costs one durability.

---

## rightClick — Charged Release

Hold right-click to charge, release to fire. Supported on `sword` and `harvest` only.

| `type` | Effect |
|---|---|
| `lunge` | Dash forward |
| `slam` | Strike the creature directly ahead |
| `boost` | Leap forward while standing |

| Field | Default | Description |
|---|---|---|
| `type` | — | `lunge` / `slam` / `boost`; any other value leaves it off |
| `chargeTime` | `30` | Ticks to full charge (20 ticks = 1 second) |
| `minCharge` | `5` | Minimum ticks before the effect fires |
| `power` | `1.0` | Effect strength |
| `range` | `3.2` | Reach of `slam` |
| `cooldown` | `20` | Item cooldown ticks after release |

> [!TIP]
> `slam` damage is based on the tool's own attack, and traits and critical hits apply.

---

## shear

Right-click sheep and other shearable mobs to collect drops, costing one durability. The tool's fortune enchantment level affects the drops.

Shearable mobs from other mods work too.

---

## Do Right-Clicks Conflict?

No. Right-clicking a block, an entity, and the air are three different situations, each triggering its own ability. They can all be configured together.

- Click a block → `till` / `path`
- Click an entity → `shear`
- Click the air → hold to charge `rightClick`
