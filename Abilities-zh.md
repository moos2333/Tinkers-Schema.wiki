[English](Abilities) | 中文

# 能力系统

[← 返回概览](Home-zh) · [近战与挖掘 →](Melee-Harvest-zh) · [远程与弹药 →](Ranged-Ammo-zh)


在工具 JSON 里加 `abilities` 块就能加特殊效果，不想要的不用写。能力按**作用**命名，分四类：

| 类别 | 能力 |
|---|---|
| 战斗 | `sweep`、`charge`（`slam`）、`offhand`、`disableShield` |
| 机动 | `charge`（`lunge`、`boost`） |
| 改造 | `ground` |
| 采集 | `harvest`、`shear` |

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
> 从旧配置迁移？`till` + `path` 合并成一个 `ground` 块加 `mode`，`rightClick` 的 `type` 改名为 `charge` 的 `effect`。旧写法在一个版本内仍可用，但会在日志里提示弃用。见[迁移说明](#迁移说明)。

---

## 哪些工具能用

| 能力 | `sword` | `harvest` | `bow` | `thrown` | `ammo` |
|---|:---:|:---:|:---:|:---:|:---:|
| `sweep` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ground` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `harvest` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `charge` | ✅ | ✅ | — | — | — |
| `offhand` | ✅ | ✅ | — | — | — |
| `disableShield` | ✅ | ✅ | — | — | — |
| `shear` | ✅ | ✅ | — | — | — |

> [!NOTE]
> 弓和投掷武器有自己的右键操作，配了 `charge` 会被忽略——不会报错，但无效。

---

## 战斗

### sweep — 横扫

攻击时同时打到周围敌人，和大剑一样。需要：攻击冷却转好、站在地上、没疾跑、不是下落攻击，且主目标要打中。

| 字段 | 默认 | 说明 |
|---|---|---|
| `radius` | `1.0` | 横扫范围，`1.0` 就是大剑的范围 |
| `damageMultiplier` | `0.0` | 副目标伤害比例；`0` 为固定 1 点，和大剑一样 |

### offhand — 副手攻击

副手持有时右键攻击 3 格内的目标。可以和 `charge` 同时用：主手右键蓄力，副手右键攻击。

伤害只来自副手工具并应用其特性，和主手武器无关。命中前后会保存并恢复目标的无敌帧状态，所以副手攻击不会干扰其他攻击的无敌帧。冷却由攻击速度推导。

| 字段 | 默认 | 说明 |
|---|---|---|
| `damageMultiplier` | `1.0` | 副手工具攻击力倍率，上限 `10.0` |
| `cooldownMultiplier` | `1.0` | 冷却倍率，范围 `0.25`–`4.0` |

### charge 的 `slam`

见下方 [charge](#charge--蓄力释放)。`slam` 重击正前方生物，伤害按工具自身攻击力算并应用全部特性。

---

## 机动

### charge — 蓄力释放

按住右键蓄力，松手触发。只有 `sword` 和 `harvest` 支持。一个 `charge` 块只能选一个效果：

| `effect` | 类别 | 效果 |
|---|---|---|
| `lunge` | 机动 | 向前突进 |
| `slam` | 战斗 | 重击正前方的生物 |
| `boost` | 机动 | 站着时向前跃起 |

| 字段 | 默认 | 说明 |
|---|---|---|
| `effect` | — | `lunge` / `slam` / `boost`，其他值视为没启用 |
| `chargeTime` | `30` | 蓄满需要的 tick 数（20 tick = 1 秒） |
| `minCharge` | `5` | 至少蓄多久才生效 |
| `power` | `1.0` | 效果强度 |
| `range` | `3.2` | `slam` 能打多远 |
| `cooldown` | `20` | 用完后的冷却 tick |

> [!TIP]
> `slam` 的伤害按工具自身攻击力算，强化和暴击都生效。

---

## 改造

### ground — 地块改造

右键地面改造方块。一个块，三种模式：

| `mode` | 效果 |
|---|---|
| `till` | 泥土、草、草径 → 耕地 |
| `path` | 草 → 草径 |
| `both` | 两次点击：草 → 草径 → 耕地 |

转换委托原版铁锄/铁铲，其他模组的钩子同样生效。每次转换扣 1 点耐久。

| 字段 | 默认 | 说明 |
|---|---|---|
| `mode` | `both` | `till`、`path` 或 `both`；其他值按 `both` 处理 |
| `radius` | `1` | 另外处理周围几格；`0` 只处理点着的那一格 |

---

## 采集

### harvest — 收割作物

右键成熟的作物、甘蔗或地狱疣即可收割，并自动把种子种回去，类似匠魂2的园艺镰。幸运附魔影响掉落，并触发 `OnScytheHarvest` 事件以兼容其他模组的钩子。每次收割扣 1 点耐久，全部工具类型可用。`radius` 可扩大到周围作物（上限 `4`），`0` 只处理点击的方块。

### shear — 剪羊毛

右键羊等可剪生物收集掉落，扣 1 点耐久。工具的幸运附魔等级会影响掉落。其他模组注册的可剪生物同样有效。

### disableShield — 破盾

加一个空块即可，没有字段。让工具像原版斧头一样击开对手举起的盾牌。仅限 PVP：只对正在格挡的另一名玩家生效。

---

## 右键冲突吗？

不冲突。右键点方块、点生物、点空气是三个不同场景，各触发对应能力，可以同时配置。

- 点方块 → `ground` / `harvest`（按方块类型自动匹配）
- 点生物 → `shear`
- 点空气 → 按住蓄力 `charge`

---

## 迁移说明

旧配置在一个版本内仍可用，日志里会有弃用警告。对照修改：

| 旧写法 | 新写法 |
|---|---|
| `"till": { "radius": 1 }` | `"ground": { "mode": "till", "radius": 1 }` |
| `"path": { "radius": 1 }` | `"ground": { "mode": "path", "radius": 1 }` |
| 两个块同时写 | `"ground": { "mode": "both", "radius": 1 }` |
| `"rightClick": { "type": "slam", "chargeTime": 30, ... }` | `"charge": { "effect": "slam", "chargeTime": 30, ... }` |
