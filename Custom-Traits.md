English | [中文](Custom-Traits-zh)

# Custom Traits

Write your own standalone traits as JSON. No coding required.

Put one trait per file in `config/tinkersschema/traits/` (or put several traits in one file as a JSON array), then add each `id` to a tool's `traits` list. For a single-trait file you can omit `id` and let the file name supply it (`bloodlust.json` → `bloodlust`); traits in an array must each declare `id`.

```json
"traits": ["bloodlust"]
```

```json
{
  "id": "bloodlust",
  "stats":      { "attackBonus": 1.0, "durabilityBonus": 100, "modifierSlots": 1 },
  "enchants":   { "minecraft:sharpness": 1 },
  "damage":     { "conditions": { "healthMin": 0.75, "chance": 0.5 }, "add": { "percent": 0.4 } },
  "knockback":  { "add": { "percent": 0.5 } },
  "mining":     { "conditions": { "onGround": true }, "add": 2.0, "multiply": 1.2 },
  "durability": { "multiply": 0.8 },
  "afterhit":   {
    "conditions": { "critical": true, "targetHealthMax": 0.3 },
    "potions": { "minecraft:poison": { "duration": 100, "amplifier": 0, "target": "target" } },
    "heal":    { "amount": 2.0, "target": "player" }
  }
}
```

## Build-time blocks

`stats` and `enchants` apply once when the tool is crafted, with no runtime cost.

| Field | Default | Description |
|---|---|---|
| `stats.attackBonus` / `miningSpeedBonus` | `0` | Added to the tool's attack / mining speed stat |
| `stats.attackSpeedMultiplier` | `1.0` | Multiplies the tool's attack speed stat |
| `stats.durabilityBonus` / `modifierSlots` | `0` | Added durability / modifier slots |
| `enchants` | — | Enchantment IDs and levels; clamped to each enchantment's max |

## Runtime blocks

`damage`, `knockback`, `mining`, `durability` and `afterhit` all share a `conditions` block. Every listed condition (including `chance`) must pass.

| Field | Default | Description |
|---|---|---|
| `conditions` | — | Conditions and trigger probability; see below |
| `conditions.chance` | `1.0` | Trigger probability `0`–`1` |

Numeric blocks use one formula:

```
result = (current + flat + base × add.percent) × multiply
```

`add` is either a number (`flat`) or `{ "flat": ..., "percent": ... }`. `base` is the tool's panel value: `damage` for `damage`/`durability`, `knock` for `knockback`, `originalSpeed` for `mining`. So `"add": { "percent": 0.4 }` adds 40% of the panel value without discarding other traits' changes; `"add": { "flat": 2.0, "percent": 0.4 }` combines both; `"multiply": 1.4` multiplies the current value, including other traits' contributions. (`base` is still accepted as an alias for `percent`.)

| Condition | Description |
|---|---|
| `chance` | Trigger probability `0`–`1` |
| `healthMin` / `healthMax` | Attacker health ratio `0`–`1` |
| `targetHealthMin` / `targetHealthMax` | Victim health ratio `0`–`1` |
| `critical` | Whether the hit is critical |
| `sprinting` / `onGround` / `inWater` | Attacker state |

`afterhit` runs only on the server, only when damage was actually dealt, and only while the victim is alive. `target` is `"player"` (attacker) or `"target"` (victim, default).

| Field | Description |
|---|---|
| `potions` | Potion IDs mapped to `{ duration, amplifier, target }`; duration in ticks |
| `heal` | Healing amount (number or `{ amount, target }`); defaults to `player` |
| `healthPercent` / `healthDelta` | Health change by max-health fraction or flat amount, defaulting to `target`; negative values reduce health |

## Multiple traits in one file

A file may also contain a JSON array of trait objects. Every `id` must be unique and must not conflict with existing Tinkers' Construct traits:

```json
[
  { "id": "bloodlust", "stats": { "attackBonus": 1.0 } },
  { "id": "stoneskin", "stats": { "durabilityBonus": 100 } }
]
```

## Names and Descriptions

Use the standard Tinkers' Construct localization keys in `config/tinkersschema/resources/assets/tinkersschema/lang/`:

```
modifier.bloodlust.name=Bloodlust
modifier.bloodlust.desc=Empowered above 75% health.
```

Add the same keys to `zh_cn.lang` for Chinese.
