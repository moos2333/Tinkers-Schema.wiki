English | [中文](Custom-Traits-zh)

# Custom Traits

Write your own standalone traits as JSON. No coding required.

Put one file per trait in `config/tinkersschema/traits/`, then add its `id` to a tool's `traits` list:

```json
"traits": ["bloodlust"]
```

```json
{
  "id": "bloodlust",
  "stats":      { "attackBonus": 1.0, "durabilityBonus": 100, "modifierSlots": 1 },
  "enchants":   { "minecraft:sharpness": 1 },
  "damage":     { "condition": { "healthMin": 0.75 }, "chance": 0.5, "add": { "base": 0.4 } },
  "knockback":  { "add": { "base": 0.5 } },
  "mining":     { "condition": { "onGround": true }, "add": 2.0, "multiply": 1.2 },
  "durability": { "multiply": 0.8 },
  "afterhit":   {
    "condition": { "critical": true, "targetHealthMax": 0.3 },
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

`damage`, `knockback`, `mining`, `durability` and `afterhit` share `condition` and `chance`.

| Field | Default | Description |
|---|---|---|
| `condition` | — | All listed conditions must hold |
| `chance` | `1.0` | Trigger probability `0`–`1` |

Numeric blocks use one formula:

```
result = (current + flat + base × add.base) × multiply
```

`add` is either a number (`flat`) or `{ "flat": ..., "base": ... }`. `base` is the tool's panel value: `damage` for `damage`/`durability`, `knock` for `knockback`, `originalSpeed` for `mining`. So `"add": { "base": 0.4 }` adds 40% of the panel damage without discarding other traits' changes, while `"multiply": 1.4` multiplies the current value.

| Condition | Description |
|---|---|
| `healthMin` / `healthMax` | Attacker health ratio `0`–`1` |
| `targetHealthMin` / `targetHealthMax` | Victim health ratio `0`–`1` |
| `critical` | Whether the hit is critical |
| `sprinting` / `onGround` / `inWater` | Attacker state |

`afterhit` runs only on the server, only when damage was actually dealt, and only while the victim is alive. `target` is `"player"` (attacker) or `"target"` (victim, default).

| Field | Description |
|---|---|
| `potions` | Potion IDs mapped to `{ duration, amplifier, target }`; duration in ticks |
| `heal` | Healing amount (number or `{ amount, target }`) |
| `healthPercent` / `healthDelta` | Health change by max-health fraction or flat amount; negative values reduce health |

## Names and Descriptions

Use the standard Tinkers' Construct localization keys in `config/tinkersschema/resources/assets/tinkersschema/lang/`:

```
modifier.bloodlust.name=Bloodlust
modifier.bloodlust.desc=Empowered above 75% health.
```

Add the same keys to `zh_cn.lang` for Chinese.
