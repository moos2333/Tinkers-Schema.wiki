<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Melee-Harvest) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Melee-Harvest-EN)

# 近战与挖掘工具

[← 返回概览](./Home) · [远程与弹药 →](./Ranged-Ammo) · [能力系统 →](./Abilities)

</div>

本栏目讲 `sword`（近战武器）和 `harvest`（挖掘工具）两种类型。通用字段见 [概览](./Home)。

---

## sword — 近战武器

用 `head` + `handle` 类部件做剑、战棍、长矛等。

### 示例：战棍

```json
{
  "id": "tinkersschema:war_club",
  "tooltype": "sword",
  "station": "table",
  "categories": ["WEAPON"],
  "traits": ["splintering"],
  "traitColors": { "splintering": "yellow" },
  "repairParts": [1, 2],
  "parts": [
    { "type": "handle", "item": "tconstruct:tool_rod" },
    { "type": "head",   "item": "tconstruct:bow_limb" },
    { "type": "head",   "item": "tconstruct:bow_limb" }
  ],
  "guiSlots": ["center", "topright", "bottomleft"]
}
```

---

## harvest — 挖掘工具

可以做镐、斧、铲或复合工具。

> [!IMPORTANT]
> `harvest` **必须填 `effectiveMaterials`**，否则工具什么也挖不了。

### 示例：镐斧

```json
{
  "id": "tinkersschema:pickaxe_axe",
  "tooltype": "harvest",
  "station": "table",
  "categories": ["HARVEST"],
  "harvestToolClass": "pickaxe",
  "effectiveMaterials": ["ROCK", "ICE", "PACKED_ICE", "PISTON", "WOOD", "GOURD"],
  "repairParts": [1, 2],
  "parts": [
    { "type": "handle", "item": "tconstruct:tool_rod" },
    { "type": "head",   "item": "tconstruct:axe_head" },
    { "type": "head",   "item": "tconstruct:pick_head" }
  ],
  "guiSlots": ["14,60", "top", "50,48"]
}
```

### 专属字段

| 字段 | 默认 | 说明 |
|---|---|---|
| `effectiveMaterials` | 空 | 能挖的方块材质，见下表 |
| `harvestToolClass` | 无 | `pickaxe` / `axe` / `shovel` 等 |
| `aoeRange` | `[1,1,1]` | 范围挖掘 `[宽,高,深]` |

<details>
<summary>可挖材质常用值（点击展开）</summary>

`ROCK`、`WOOD`、`GRASS`、`DIRT`、`SAND`、`ICE`、`PACKED_ICE`、`IRON`、`ANVIL`、`GLASS`、`LEAVES`、`PLANTS`、`CACTUS`、`CLAY`、`GOURD`、`WEB`、`PISTON`、`SNOW`、`TNT`

不区分大小写。未知值会被忽略并在日志里提示。

</details>

---

## 加名字和模型

在 `config/tinkersschema/resources/assets/tinkersschema/` 下：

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
    "layer0": "tconstruct:items/pickaxe/handle",
    "layer1": "tinkersschema:items/tools/pickaxe_axe/axe",
    "layer2": "tinkersschema:items/tools/pickaxe_axe/pick",
    "broken1": "tinkersschema:items/tools/pickaxe_axe/axe_broken"
  }
}
```

贴图放 `textures/items/tools/pickaxe_axe/`，文件名与 `textures` 里写的一致（16×16 灰度图）。

> [!TIP]
> `broken1` 是工具快坏时显示的贴图，可选。贴图用灰度，匠魂会按材料自动上色。

### 强化覆盖贴图

自定义工具名匹配不到匠魂的强化贴图表。在模型旁放同名 `.mod.json` 指定：

```json
{
  "textures": {
    "sharpness": "tconstruct:items/pickaxe/mod_sharpness",
    "diamond": "tconstruct:items/pickaxe/mod_diamond"
  }
}
```

键是强化 ID，值用模型所基于的原版工具贴图，保持 UV 对齐。

---

## 能加什么能力

`sword` 和 `harvest` 支持全部五种能力，包括其他工具类型没有的 `rightClick` 蓄力和 `shear` 剪羊毛。详见 [能力系统](./Abilities)。
