[English](Custom-Traits) | 中文

# 自定义特性

用 JSON 自己做独立特性，不用写代码。

每个特性一个文件，放进 `config/tinkersschema/traits/`，再把这个 `id` 加到工具配置的 `traits` 列表里：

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

## 构建期块

`stats` 与 `enchants` 在工具合成时写入 NBT，不产生运行时开销。

| 字段 | 默认 | 说明 |
|---|---|---|
| `stats.attackBonus` / `miningSpeedBonus` | `0` | 攻击力 / 挖掘速度加成 |
| `stats.attackSpeedMultiplier` | `1.0` | 攻速倍率 |
| `stats.durabilityBonus` / `modifierSlots` | `0` | 耐久 / 强化槽加成 |
| `enchants` | — | 附魔 ID 与等级，封顶到附魔自身上限 |

## 运行期块

`damage`、`knockback`、`mining`、`durability`、`afterhit` 共享 `condition` 与 `chance`。

| 字段 | 默认 | 说明 |
|---|---|---|
| `condition` | — | 列出的条件需全部满足 |
| `chance` | `1.0` | 触发概率 `0`–`1` |

数值块统一使用一条公式：

```
result = (current + flat + base × add.base) × multiply
```

`add` 可写数字（即 `flat`），或 `{ "flat": ..., "base": ... }`。`base` 是工具的面板值：`damage`/`durability` 用面板伤害，`knockback` 用工具击退，`mining` 用面板挖掘速度。所以 `"add": { "base": 0.4 }` 表示加 40% 面板伤害，不会覆盖其他特性的累积结果；`"multiply": 1.4` 则是乘当前值。

| 条件 | 说明 |
|---|---|
| `healthMin` / `healthMax` | 攻击者血量比例 `0`–`1` |
| `targetHealthMin` / `targetHealthMax` | 目标血量比例 `0`–`1` |
| `critical` | 是否暴击 |
| `sprinting` / `onGround` / `inWater` | 攻击者状态 |

`afterhit` 仅在服务端、确实造成伤害且目标存活时触发。`target` 为 `"player"`（攻击者）或 `"target"`（被击中者，默认）。

| 字段 | 说明 |
|---|---|
| `potions` | 药水 ID 映射到 `{ duration, amplifier, target }`，duration 单位为 tick |
| `heal` | 回复量（数字或 `{ amount, target }`） |
| `healthPercent` / `healthDelta` | 按最大血量比例或直接调整血量，负值扣血 |

## 名称与描述

按匠魂2标准本地化键，写在 `config/tinkersschema/resources/assets/tinkersschema/lang/` 下：

```
modifier.bloodlust.name=嗜血
modifier.bloodlust.desc=血量高于 75% 时获得强化。
```

在 `en_us.lang` 里写对应英文即可。
