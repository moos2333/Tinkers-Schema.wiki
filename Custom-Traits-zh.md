[English](Custom-Traits) | 中文

# 自定义特性

用 JSON 自己做独立特性，不用写代码。

每个文件放一个特性，存进 `config/tinkersschema/traits/`（也可以把多个特性写成一个 JSON 数组放在同一文件），再把这个 `id` 加到工具配置的 `traits` 列表里。单特性文件可省略 `id`，直接用文件名作为 ID（`bloodlust.json` → `bloodlust`）；数组里的每个特性必须写明 `id`。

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

## 构建期块

`stats` 与 `enchants` 在工具合成时写入 NBT，不产生运行时开销。

| 字段 | 默认 | 说明 |
|---|---|---|
| `stats.attackBonus` / `miningSpeedBonus` | `0` | 攻击力 / 挖掘速度加成 |
| `stats.attackSpeedMultiplier` | `1.0` | 攻速倍率 |
| `stats.durabilityBonus` / `modifierSlots` | `0` | 耐久 / 强化槽加成 |
| `enchants` | — | 附魔 ID 与等级，封顶到附魔自身上限 |

## 运行期块

`damage`、`knockback`、`mining`、`durability`、`afterhit` 共用一个 `conditions` 块，其中列出的条件（包括 `chance`）需全部满足。

| 字段 | 默认 | 说明 |
|---|---|---|
| `conditions` | — | 触发条件与概率，见下表 |
| `conditions.chance` | `1.0` | 触发概率 `0`–`1` |

数值块统一使用一条公式：

```
result = (current + flat + base × add.percent) × multiply
```

`add` 可写数字（即 `flat`），或 `{ "flat": ..., "percent": ... }`。`base` 是工具的面板值：`damage`/`durability` 用面板伤害，`knockback` 用工具击退，`mining` 用面板挖掘速度。所以 `"add": { "percent": 0.4 }` 表示加 40% 面板值，不会覆盖其他特性的累积结果；`"add": { "flat": 2.0, "percent": 0.4 }` 两者叠加；`"multiply": 1.4` 则是乘当前值（包含其他特性的加成）。（`base` 仍可作为 `percent` 的别名使用。）

| 条件 | 说明 |
|---|---|
| `chance` | 触发概率 `0`–`1` |
| `healthMin` / `healthMax` | 攻击者血量比例 `0`–`1` |
| `targetHealthMin` / `targetHealthMax` | 目标血量比例 `0`–`1` |
| `critical` | 是否暴击 |
| `sprinting` / `onGround` / `inWater` | 攻击者状态 |

`afterhit` 仅在服务端、确实造成伤害且目标存活时触发。`target` 为 `"player"`（攻击者）或 `"target"`（被击中者，默认）。

| 字段 | 说明 |
|---|---|
| `potions` | 药水 ID 映射到 `{ duration, amplifier, target }`，duration 单位为 tick |
| `heal` | 回复量（数字或 `{ amount, target }`），默认作用于 `player` |
| `healthPercent` / `healthDelta` | 按最大血量比例或直接调整血量，默认作用于 `target`，负值扣血 |

## 一个文件放多个特性

文件顶层也可以是一个 JSON 数组，一次写多个特性。每个 `id` 仍需唯一，且不能与匠魂2已有特性冲突：

```json
[
  { "id": "bloodlust", "stats": { "attackBonus": 1.0 } },
  { "id": "stoneskin", "stats": { "durabilityBonus": 100 } }
]
```

## 名称与描述

按匠魂2标准本地化键，写在 `config/tinkersschema/resources/assets/tinkersschema/lang/` 下：

```
modifier.bloodlust.name=嗜血
modifier.bloodlust.desc=血量高于 75% 时获得强化。
```

在 `en_us.lang` 里写对应英文即可。
