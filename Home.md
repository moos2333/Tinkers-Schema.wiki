<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Home) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Home-EN)

# Tinkers' Schema

**用 JSON 自己做匠魂工具 · Minecraft 1.12.2 · Forge**

</div>

> [!NOTE]
> 把工具写成 JSON 放进 `config/tinkersschema/tools/`，重启游戏，它就能在工具站里合成。**不用写代码。**

## 栏目

| 栏目 | 内容 |
|---|---|
| **概览**（本页） | 安装、文件放哪、通用概念、通用字段 |
| [近战与挖掘工具](./Melee-Harvest) | 剑、镐斧等：`sword`、`harvest` |
| [远程与弹药工具](./Ranged-Ammo) | 弓、投掷武器、箭：`bow`、`thrown`、`ammo` |
| [能力系统](./Abilities) | 横扫、耕地、蓄力、剪羊毛等效果 |

---

## 安装

1. 装好 Forge（1.12.2）和 **Tinkers' Construct 2**（必需前置）
2. 把本模组 jar 放进 `mods/`
3. 启动一次游戏，会自动建好配置目录
4. 按下面的目录结构放好文件，重启

> [!TIP]
> 模型、贴图、语言文件可以直接放 config 目录，不需要 Resource Loader。只有坚持用 `.minecraft/resources/` 时才需要它。

---

## 文件放哪

```
.minecraft/
├── config/tinkersschema/
│   ├── tools/                          工具 JSON
│   │   └── <工具名>.json
│   └── resources/assets/<命名空间>/    资源文件
│       ├── lang/
│       │   ├── zh_cn.lang
│       │   └── en_us.lang
│       ├── models/item/tools/
│       │   └── <工具名>.tcon.json
│       └── textures/items/tools/<工具名>/
│           └── <层名>.png
└── resources/<命名空间>/               （可选，Resource Loader 布局）
```

**命名空间**取自工具的 `id`：`tinkersschema:pickaxe_axe` 就读 `assets/tinkersschema/`。

> [!WARNING]
> 改 JSON 要**重启游戏**。改贴图、语言、模型只需游戏内按 `F3+T` 重载资源。

---

## 通用概念

| 概念 | 说明 |
|---|---|
| **部件** | 工具的组成零件，如手柄、镐头、弓臂。直接引用匠魂自带的部件 ID，不用自己创建 |
| **材料** | 在工具站合成时给部件选的材质，决定属性和外观颜色 |
| **特性** | 材料自带或用 `traits` 写在工具上的被动效果 |
| **强化** | 在工具锻造台用强化物品加的效果，数量由 `modifiers` 决定 |
| **工具站 / 锻造台** | `station: "table"` 是基础台，`"forge"` 是带强化槽的高级台 |

---

## 通用字段

每种工具都要填这些。类型专属字段见对应栏目。

<details>
<summary>通用字段表（点击展开）</summary>

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 工具 ID，如 `tinkersschema:my_tool`。省略前缀时用 `tinkersschema` |
| `tooltype` | 是 | `sword`、`harvest`、`bow`、`thrown`、`ammo` |
| `parts` | 是 | 部件列表，至少一项。每项填 `type`（部位）和 `item`（部件 ID） |
| `station` | 否 | `table` 工具站（默认）/ `forge` 锻造台 |
| `categories` | 否 | `WEAPON`、`HARVEST`、`TOOL`、`NO_MELEE`、`PROJECTILE` 等 |
| `modifiers` | 否 | 锻造台的强化槽位数 |
| `traits` | 否 | 工具自带的特性 ID 数组 |
| `traitColors` | 否 | 特性颜色，如 `{ "sharp": "red" }` |
| `repairParts` | 否 | 用哪个部件修复，索引从 `0` 起 |
| `repairModifiers` | 否 | 如 `{ "1": 1.5 }` |
| `guiSlots` | 否 | 部件在合成界面里的位置 |
| `stats` | 否 | 数值属性，不写用默认值 |
| `abilities` | 否 | 特殊效果，见 [能力系统](./Abilities) |

</details>

<details>
<summary>部件部位 type 可填值（点击展开）</summary>

| `type` | 用途 |
|---|---|
| `head` | 通用头部/刃 |
| `handle` | 手柄 |
| `extra` | 额外绑带/装饰 |
| `bowlimb` | 弓臂 |
| `bowstring` | 弓弦 |
| `arrowhead` | 箭头 |
| `arrowshaft` | 箭杆 |
| `fletching` | 羽毛 |

</details>

<details>
<summary>GUI 槽位 guiSlots（点击展开）</summary>

按顺序对应每个部件。可填预设：`topleft`、`top`、`topright`、`left`、`center`、`middle`、`right`、`bottomleft`、`bottom`、`bottomright`；也可写坐标如 `"14,60"`。不填自动排布。

</details>

---

## 数值 stats

<details>
<summary>常用数值（点击展开）</summary>

| 字段 | 默认 | 说明 |
|---|---|---|
| `damagePotential` | `1.0` | 伤害潜力 |
| `attackSpeed` | `1.6` | 攻击速度 |
| `knockback` | `1.0` | 击退 |
| `bonusAttack` | `0.0` | 额外攻击力 |
| `attackMultiplier` | `1.0` | 攻击倍率 |
| `durabilityMultiplier` | `1.0` | 耐久倍率 |
| `repairModifier` | `1.0` | 修复倍率 |
| `miningSpeedModifier` | `1.0` | 挖掘速度 |
| `damageCutoff` | `15.0` | 伤害阈值 |

远程工具还有专属数值，见 [远程与弹药](./Ranged-Ammo)。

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

`harvest` 必须填 `effectiveMaterials`，否则可挖材质是空的。同时确认 `harvestToolClass` 填对了。详见 [近战与挖掘](./Melee-Harvest)。

</details>

<details>
<summary>改了 JSON 但游戏里没变化？</summary>

工具 JSON 只在启动时读取，必须重启游戏。

</details>

---

## 许可

MIT。
