<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Home) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Home-EN)

# Tinkers' Schema

**用 JSON 自己做匠魂工具 · Minecraft 1.12.2 · Forge**

</div>

> [!NOTE]
> 把工具写成 JSON 放进 `config/tinkersschema/tools/`，重启游戏，它就能在工具站里合成。**不用写代码。**

---

## 目录

[安装](#安装) · [做一个工具](#做一个工具) · [工具类型](#工具类型) · [能力](#能力) · [字段速查](#字段速查) · [常见问题](#常见问题)

---

## 安装

1. 装好 Forge（1.12.2）和 **Tinkers' Construct 2**（必需前置）
2. 把本模组 jar 放进 `mods/`
3. 启动一次游戏，会自动建好 `config/tinkersschema/tools/` 目录
4. 把工具 JSON 放进去，重启

> [!TIP]
> 模型、贴图、语言文件可以直接放 config 目录，不需要 Resource Loader。只有坚持用 `.minecraft/resources/` 时才需要它。

---

## 做一个工具

以一把"镐斧"为例，跟着做一遍就会了。

### 1. 写 JSON

在 `config/tinkersschema/tools/` 建 `pickaxe_axe.json`：

```json
{
  "id": "tinkersschema:pickaxe_axe",
  "tooltype": "harvest",
  "station": "table",
  "categories": ["HARVEST"],
  "harvestToolClass": "pickaxe",
  "effectiveMaterials": ["ROCK", "WOOD", "ICE"],
  "parts": [
    { "type": "handle", "item": "tconstruct:tool_rod" },
    { "type": "head",   "item": "tconstruct:axe_head" },
    { "type": "head",   "item": "tconstruct:pick_head" }
  ],
  "guiSlots": ["top", "topright", "bottomright"]
}
```

### 2. 加名字和模型

在 `config/tinkersschema/resources/assets/tinkersschema/` 下建这些文件：

```
lang/zh_cn.lang                              工具名与描述
models/item/tools/pickaxe_axe.tcon.json      模型
textures/items/tools/pickaxe_axe/axe.png     贴图（16×16 灰度）
textures/items/tools/pickaxe_axe/pick.png
textures/items/tools/pickaxe_axe/handle.png
```

`lang/zh_cn.lang`：

```properties
item.tinkersschema.pickaxe_axe.name=镐尖斧
item.tinkersschema.pickaxe_axe.desc=兼具镐与斧的挖掘工具。\n挖掘较慢，耐久更高。
```

`models/item/tools/pickaxe_axe.tcon.json`：

```json
{
  "loader": "tconstruct:tool",
  "parent": "forge:item/default",
  "textures": {
    "layer0": "tinkersschema:items/tools/pickaxe_axe/handle",
    "layer1": "tinkersschema:items/tools/pickaxe_axe/axe",
    "layer2": "tinkersschema:items/tools/pickaxe_axe/pick"
  }
}
```

### 3. 重启进游戏

工具站里就能合成这把镐斧了。

> [!WARNING]
> 改 JSON 要**重启游戏**。改贴图、语言、模型只需游戏内按 `F3+T` 重载资源。

> [!TIP]
> 贴图用灰度即可，匠魂会按部件材料自动上色，一张图适配所有材料。

---

## 工具类型

| `tooltype` | 做什么用 |
|---|---|
| `sword` | 近战武器 |
| `harvest` | 挖掘工具（可带范围） |
| `bow` | 弓 |
| `thrown` | 投掷武器，用自身耐久当弹药 |
| `ammo` | 弹药，给弓发射用；不能徒手扔 |

---

## 能力

在 JSON 里加 `abilities` 块就能给工具加特殊效果，不想要的不用写。

```json
"abilities": {
  "sweep":      { "radius": 1.0, "damageMultiplier": 0.33 },
  "till":       { "radius": 1 },
  "path":       { "radius": 1 },
  "rightClick": { "type": "lunge", "chargeTime": 20, "power": 1.0 },
  "shear":      {}
}
```

| 能力 | 效果 | 可用工具 |
|---|---|---|
| `sweep` | 横扫周围敌人，像大剑 | 全部 |
| `till` | 右键地面变耕地 | 全部 |
| `path` | 右键草地变草径 | 全部 |
| `rightClick` | 按住右键蓄力，松手释放效果 | 仅 `sword`、`harvest` |
| `shear` | 右键羊等生物剪毛 | 仅 `sword`、`harvest` |

### 常用参数

**横扫 `sweep`**

| 字段 | 默认 | 说明 |
|---|---|---|
| `radius` | `1.0` | 横扫范围，`1.0` 就是大剑的范围 |
| `damageMultiplier` | `0.0` | 副目标伤害比例；`0` 为固定 1 点，和大剑一样 |

**耕地 / 草径 `till` / `path`**

| 字段 | 默认 | 说明 |
|---|---|---|
| `radius` | `1` | 另外处理周围几格；`0` 只处理点着的那一格 |

> 两个都配时是**两次右键**：第一次草 → 草径，第二次草径 → 耕地。

**蓄力 `rightClick`**

| 字段 | 默认 | 说明 |
|---|---|---|
| `type` | — | `lunge` 前冲 / `slam` 重击 / `boost` 前跃 |
| `chargeTime` | `30` | 蓄满需要的 tick 数（20 tick = 1 秒） |
| `minCharge` | `5` | 至少蓄多久才生效 |
| `power` | `1.0` | 效果强度 |
| `range` | `3.2` | `slam` 能打多远 |
| `cooldown` | `20` | 用完后的冷却 tick |

> `slam` 的伤害按工具本身的攻击力计算，强化和暴击都生效。

---

## 字段速查

<details>
<summary>常用字段（点击展开）</summary>

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 工具 ID，如 `tinkersschema:my_tool`。省略前缀时用 `tinkersschema` |
| `tooltype` | 是 | 五种类型之一 |
| `parts` | 是 | 部件列表，至少一项。`type` 填部位，`item` 填部件 ID |
| `station` | 否 | `table` 工具站（默认）/ `forge` 工具锻造台 |
| `categories` | 否 | `WEAPON`、`HARVEST`、`TOOL` 等分类 |
| `modifiers` | 否 | 锻造台的强化槽位数 |
| `traits` | 否 | 工具自带的特性 ID |
| `effectiveMaterials` | `harvest` | 能挖的方块材质，**不填就什么也挖不了** |
| `harvestToolClass` | 否 | `pickaxe` / `axe` / `shovel` 等 |
| `aoeRange` | 否 | 范围挖掘 `[宽,高,深]`，默认 `[1,1,1]` |
| `repairParts` | 否 | 用哪个部件修复，从 `0` 开始数 |
| `stats` | 否 | 攻击力、耐久、速度等数值，不写就用默认值 |

**部件 `type` 可填**：`head`、`handle`、`extra`、`bowlimb`、`bowstring`、`arrowhead`、`arrowshaft`、`fletching`

**`effectiveMaterials` 常用值**：`ROCK`、`WOOD`、`GRASS`、`DIRT`、`SAND`、`ICE`、`IRON`、`GLASS`、`LEAVES`、`CACTUS`、`CLAY`、`WEB`（不区分大小写）

</details>

<details>
<summary>数值 stats（点击展开）</summary>

| 字段 | 默认 | 说明 |
|---|---|---|
| `damagePotential` | `1.0` | 伤害潜力 |
| `attackSpeed` | `1.6` | 攻击速度 |
| `knockback` | `1.0` | 击退 |
| `bonusAttack` | `0.0` | 额外攻击力 |
| `durabilityMultiplier` | `1.0` | 耐久倍率 |
| `miningSpeedModifier` | `1.0` | 挖掘速度 |
| `damageCutoff` | `15.0` | 伤害阈值 |
| `drawSpeedMultiplier` | `1.0` | 拉弓速度（弓） |
| `baseProjectileDamage` | `0.0` | 箭矢伤害（弓） |
| `projectileSpeedMultiplier` | `1.0` | 箭速（弓） |
| `baseInaccuracy` | `0.0` | 散布（弓） |

</details>

---

## 匠魂手册

想让工具出现在匠魂手册里，在 `assets/<命名空间>/book/` 下放：

```
book/index.json
book/sections/tools.json
book/zh_cn/tools/<工具名>.json
```

格式沿用匠魂 2 的手册页面。

---

## 常见问题

<details>
<summary>工具显示成紫黑块 / 没有名字？</summary>

缺资源文件。补上 `.tcon.json`、贴图和 `.lang`，再按 `F3+T` 重载。

</details>

<details>
<summary>挖掘工具挖不动东西？</summary>

`harvest` 必须填 `effectiveMaterials`，否则可挖材质是空的。同时确认 `harvestToolClass` 填对了。

</details>

<details>
<summary>横扫不触发？</summary>

横扫沿用大剑条件：攻击冷却转好、站在地上、没疾跑、不是下落攻击，且主目标要打中。

</details>

<details>
<summary>弓和投掷武器上蓄力没反应？</summary>

这两类有自己的右键操作（拉弓、投掷），不支持 `rightClick`，配置会被忽略。

</details>

<details>
<summary>耕地和草径都配了，为什么要点两次？</summary>

设计如此：第一次草变草径，第二次才把草径变成耕地。

</details>

---

## 许可

MIT。
