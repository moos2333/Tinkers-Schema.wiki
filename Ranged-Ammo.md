<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Ranged-Ammo) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Ranged-Ammo-EN)

# 远程与弹药工具

[← 返回概览](./Home) · [← 近战与挖掘](./Melee-Harvest) · [能力系统 →](./Abilities)

</div>

本栏目讲 `bow`（弓）、`thrown`（投掷武器）和 `ammo`（弹药）。通用字段见 [概览](./Home)。

---

## bow — 弓

用 `bowlimb`（弓臂）+ `bowstring`（弓弦）+ `extra`（绑带）等部件。

### 示例：发条弓

```json
{
  "id": "tinkersschema:clockwork_bow",
  "tooltype": "bow",
  "station": "forge",
  "categories": ["WEAPON"],
  "modifiers": 5,
  "ammo": ["tconstruct:shuriken"],
  "traits": ["dense"],
  "crosshair": "X",
  "parts": [
    { "type": "bowlimb",   "item": "tconstruct:bow_limb" },
    { "type": "extra",     "item": "tconstruct:tough_binding" },
    { "type": "extra",     "item": "tconstruct:tough_binding" },
    { "type": "bowstring", "item": "tconstruct:bow_string" }
  ],
  "guiSlots": ["center", "top", "bottom", "right"]
}
```

### 专属字段

| 字段 | 默认 | 说明 |
|---|---|---|
| `ammo` | 自动 | 可用弹药 ID 列表。不填则包含原版箭及本模组所有 `ammo`/`thrown` 工具 |
| `crosshair` | `SQUARE` | 准星样式：`X`、`INVERSE`、`PLUS`、`T`、`SQUARE` |

### 专属数值（写在 `stats` 里）

| 字段 | 默认 | 说明 |
|---|---|---|
| `drawSpeedMultiplier` | `1.0` | 拉弓速度 |
| `rangeMultiplier` | `1.0` | 射程 |
| `baseProjectileDamage` | `0.0` | 箭矢基础伤害 |
| `projectileDamageModifier` | `1.0` | 箭矢伤害倍率 |
| `baseInaccuracy` | `0.0` | 散布 |
| `projectileSpeedMultiplier` | `1.0` | 箭速 |
| `drawMoveSpeed` | 未设置 | 拉弓时移动速度修正 |

---

## thrown — 投掷武器

用手柄当弹药源：每次投掷消耗自身耐久。

### 示例：飞刀

```json
{
  "id": "tinkersschema:throwing_knife",
  "tooltype": "thrown",
  "station": "forge",
  "categories": ["NO_MELEE", "PROJECTILE"],
  "projectile": "shuriken",
  "throwSpeed": 2.1,
  "cooldown": 4,
  "durabilityPerAmmo": 10,
  "parts": [
    { "type": "arrowshaft", "item": "tconstruct:arrow_shaft" },
    { "type": "arrowhead",  "item": "tconstruct:arrow_head" },
    { "type": "fletching",  "item": "tconstruct:fletching" }
  ],
  "guiSlots": ["top", "center", "bottom"]
}
```

### 专属字段

| 字段 | 默认 | 说明 |
|---|---|---|
| `projectile` | `shuriken` | 飞行物外观：`shuriken`、`arrow`、`bolt` |
| `throwSpeed` | `2.1` | 投掷初速度 |
| `cooldown` | `4` | 两次投掷间隔（tick，20 tick = 1 秒） |
| `durabilityPerAmmo` | `10` | 每次投掷消耗的耐久 |

> `thrown` 工具也会自动加入弓的默认弹药列表，可以直接用弓射出去。

---

## ammo — 弹药

独立弹药，给弓发射用，**不能徒手投掷**。

### 示例：宽头箭

```json
{
  "id": "tinkersschema:broadhead_arrow",
  "tooltype": "ammo",
  "station": "table",
  "categories": ["NO_MELEE", "PROJECTILE"],
  "projectile": "arrow",
  "durabilityPerAmmo": 10,
  "parts": [
    { "type": "arrowshaft", "item": "tconstruct:arrow_shaft" },
    { "type": "arrowhead",  "item": "tconstruct:arrow_head" },
    { "type": "fletching",  "item": "tconstruct:fletching" }
  ],
  "guiSlots": ["top", "center", "bottom"]
}
```

### 专属字段

| 字段 | 默认 | 说明 |
|---|---|---|
| `projectile` | `shuriken` | 飞行物外观：`shuriken`、`arrow`、`bolt` |
| `durabilityPerAmmo` | `10` | 每次发射消耗的耐久 |

---

## 准星与模型

弓可以用 `crosshair` 换准星。模型、贴图、语言的放法和近战工具一样，见 [概览 · 文件放哪](./Home#文件放哪) 和 [近战与挖掘 · 加名字和模型](./Melee-Harvest#加名字和模型)。

> [!NOTE]
> 弓和投掷武器有自己的右键操作（拉弓、投掷），所以不支持 `rightClick` 蓄力能力。
