<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Abilities) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Abilities-EN)

# 能力系统

[← 返回概览](./Home) · [近战与挖掘 →](./Melee-Harvest) · [远程与弹药 →](./Ranged-Ammo)

</div>

在工具 JSON 里加 `abilities` 块就能加特殊效果。不想要的不用写。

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

## 哪些工具能用

| 能力 | `sword` | `harvest` | `bow` | `thrown` | `ammo` |
|---|:---:|:---:|:---:|:---:|:---:|
| `sweep` 横扫 | ✅ | ✅ | ✅ | ✅ | ✅ |
| `till` 耕地 | ✅ | ✅ | ✅ | ✅ | ✅ |
| `path` 草径 | ✅ | ✅ | ✅ | ✅ | ✅ |
| `rightClick` 蓄力 | ✅ | ✅ | — | — | — |
| `shear` 剪羊毛 | ✅ | ✅ | — | — | — |

> [!NOTE]
> 弓和投掷武器有自己的右键操作，配了 `rightClick` 会被忽略——不会报错，但也无效。

---

## sweep — 横扫

攻击时同时打到周围敌人，和大剑一样。需要：攻击冷却转好、站在地上、没疾跑、不是下落攻击，且主目标要打中。

| 字段 | 默认 | 说明 |
|---|---|---|
| `radius` | `1.0` | 横扫范围，`1.0` 就是大剑的范围 |
| `damageMultiplier` | `0.0` | 副目标伤害比例；`0` 为固定 1 点，和大剑一样 |

---

## till / path — 耕地 / 草径

右键地面改变方块：

- `till`：泥土、草、草径 → 耕地
- `path`：草 → 草径

| 字段 | 默认 | 说明 |
|---|---|---|
| `radius` | `1` | 另外处理周围几格；`0` 只处理点着的那一格 |

> [!NOTE]
> 两个都配时是**两次右键**：第一次草 → 草径，第二次草径 → 耕地。每次各扣 1 点耐久。

---

## rightClick — 蓄力释放

按住右键蓄力，松手触发。只有 `sword` 和 `harvest` 支持。

| `type` | 效果 |
|---|---|
| `lunge` | 向前突进 |
| `slam` | 重击正前方的生物 |
| `boost` | 站着时向前跃起 |

| 字段 | 默认 | 说明 |
|---|---|---|
| `type` | — | `lunge` / `slam` / `boost`，其他值视为没启用 |
| `chargeTime` | `30` | 蓄满需要的 tick 数（20 tick = 1 秒） |
| `minCharge` | `5` | 至少蓄多久才生效 |
| `power` | `1.0` | 效果强度 |
| `range` | `3.2` | `slam` 能打多远 |
| `cooldown` | `20` | 用完后的冷却 tick |

> [!TIP]
> `slam` 的伤害按工具自身攻击力算，强化和暴击都生效。

---

## shear — 剪羊毛

右键羊等可剪生物收集掉落，扣 1 点耐久。工具的幸运附魔等级会影响掉落。

其他模组注册的可剪生物同样有效。

---

## 右键冲突吗？

不冲突。右键点方块、点生物、点空气是三个不同场景，各触发对应能力，可以同时配置。

- 点方块 → `till` / `path`
- 点生物 → `shear`
- 点空气 → 按住蓄力 `rightClick`
