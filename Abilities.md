English | [中文](Abilities-zh)

# Abilities

[← Overview](Home) · [Melee & Harvest →](Melee-Harvest) · [Ranged & Ammo →](Ranged-Ammo)


Add an `abilities` block to a tool's JSON to give it special effects. Omit any you don't want. Abilities are named by what they do and grouped into four categories:

| Category | Abilities |
|---|---|
| Combat | `sweep`, `charge` with `slam`, `offhand`, `disableShield` |
| Mobility | `charge` with `lunge` or `boost` |
| Terrain | `ground` |
| Gathering | `harvest`, `shear` |

```json
"abilities": {
  "sweep":         { "radius": 1.0, "damageMultiplier": 0.33 },
  "ground":        { "mode": "both", "radius": 1 },
  "harvest":       { "radius": 1 },
  "shear":         {},
  "disableShield": {},
  "offhand":       { "damageMultiplier": 1.0 },
  "charge":  { "effect": "slam", "chargeTime": 30, "minCharge": 5,
               "power": 1.0, "range": 3.2, "cooldown": 20 }
}
```

> [!IMPORTANT]
> Migrating from an older config? `till` + `path` are now one `ground` block with `mode`, and `rightClick` with `type` is now `charge` with `effect`. The old keys still load for one version and print a deprecation warning. See [Migration](#migration).

---

## Availability

| Ability | `sword` | `harvest` | `bow` | `thrown` | `ammo` |
|---|:---:|:---:|:---:|:---:|:---:|
| `sweep` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ground` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `harvest` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `charge` | ✅ | ✅ | — | — | — |
| `offhand` | ✅ | ✅ | — | — | — |
| `disableShield` | ✅ | ✅ | — | — | — |
| `shear` | ✅ | ✅ | — | — | — |

> [!NOTE]
> Bows and thrown weapons have their own right-click actions. Setting `charge` on them is ignored — no error, just no effect.

---

## Combat

### sweep

Hits nearby enemies as you attack, like a broadsword. Requires: attack cooldown ready, on the ground, not sprinting, not a falling attack, and the main target must be hit.

| Field | Default | Description |
|---|---|---|
| `radius` | `1.0` | Sweep reach; `1.0` matches the broadsword |
| `damageMultiplier` | `0.0` | Damage to extra targets; `0` is a flat 1 point, like the broadsword |

### offhand

Right-click with the tool in the off-hand to attack up to three blocks away. Works alongside `charge`: main-hand right-click charges, off-hand right-click attacks.

Damage comes from the off-hand tool alone and applies its traits, regardless of the main-hand weapon. The target's hurt resistance and last damage are saved and restored around the hit, so off-hand attacks don't interfere with invulnerability ticks from other hits. Cooldown is derived from attack speed.

| Field | Default | Description |
|---|---|---|
| `damageMultiplier` | `1.0` | Multiplier on the off-hand tool's attack, capped at `10.0` |
| `cooldownMultiplier` | `1.0` | Scales the derived cooldown, clamped to `0.25`–`4.0` |

### charge with `slam`

See [charge](#charge--charged-release) below. `slam` strikes the creature directly ahead; damage comes from the tool's own attack and goes through its traits.

---

## Mobility

### charge — Charged Release

Hold right-click to charge, release to fire. Supported on `sword` and `harvest` only. One `charge` block selects one effect:

| `effect` | Category | Effect |
|---|---|---|
| `lunge` | Mobility | Dash forward |
| `slam` | Combat | Strike the creature directly ahead |
| `boost` | Mobility | Leap forward while standing |

| Field | Default | Description |
|---|---|---|
| `effect` | — | `lunge` / `slam` / `boost`; any other value leaves it off |
| `chargeTime` | `30` | Ticks to full charge (20 ticks = 1 second) |
| `minCharge` | `5` | Minimum ticks before the effect fires |
| `power` | `1.0` | Effect strength |
| `range` | `3.2` | Reach of `slam` |
| `cooldown` | `20` | Item cooldown ticks after release |

> [!TIP]
> `slam` damage is based on the tool's own attack, and traits and critical hits apply.

---

## Terrain

### ground

Right-click the ground to work the soil. One block, three modes:

| `mode` | Effect |
|---|---|
| `till` | Dirt, grass, grass path → farmland |
| `path` | Grass → grass path |
| `both` | Two-click chain: grass → grass path → farmland |

Conversion delegates to the vanilla iron hoe and iron shovel, so other mods' hooks still apply. Each conversion costs one durability.

| Field | Default | Description |
|---|---|---|
| `mode` | `both` | `till`, `path` or `both`; any other value behaves as `both` |
| `radius` | `1` | Extra blocks around the clicked one; `0` affects only that block |

---

## Gathering

### harvest

Right-click a mature crop, reed or nether wart to harvest it and replant the seed automatically, like the Tinkers' Construct kama. Fortune affects the drops, and the `OnScytheHarvest` event fires so other mods' hooks still apply. One durability per harvest. Available on every tool type. `radius` extends the harvest to nearby crops (capped at `4`); `0` harvests only the clicked block.

### shear

Right-click sheep and other shearable mobs to collect drops, costing one durability. The tool's fortune enchantment level affects the drops. Shearable mobs from other mods work too.

### disableShield

An empty block that lets the tool knock away a raised shield, like a vanilla axe. No fields — just add it to enable.

---

## Do Right-Clicks Conflict?

No. Right-clicking a block, an entity, and the air are three different situations, each triggering its own ability. They can all be configured together.

- Click a block → `ground` / `harvest` (whichever matches the block)
- Click an entity → `shear`
- Click the air → hold to charge `charge`

---

## Migration

Old configs are still accepted for one version, with a warning in the log. Update them like this:

| Old | New |
|---|---|
| `"till": { "radius": 1 }` | `"ground": { "mode": "till", "radius": 1 }` |
| `"path": { "radius": 1 }` | `"ground": { "mode": "path", "radius": 1 }` |
| both blocks together | `"ground": { "mode": "both", "radius": 1 }` |
| `"rightClick": { "type": "slam", "chargeTime": 30, ... }` | `"charge": { "effect": "slam", "chargeTime": 30, ... }` |
