<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Home) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Home-EN)

# Tinkers' Schema

**数据驱动的匠魂 2 工具注册框架 · Minecraft 1.12.2 · Forge**

</div>

Tinkers' Schema 让你用 **JSON 文件**定义工具，无需写一行 Java 代码。每个由它注册的工具都是匠魂工具系统的完整成员：可以在工具站/工具锻造台合成、可以修复、可以加强化、兼容所有匠魂材料。

**它只增加新条目，绝不修改匠魂 2 的原版内容。**

---

## 目录

- [特性](#特性)
- [安装](#安装)
- [快速开始](#快速开始)
- [工具类型](#工具类型)
- [配置文件完整字段](#配置文件完整字段)
- [能力系统](#能力系统)
- [部件类型](#部件类型)
- [数值字段 stats](#数值字段-stats)
- [GUI 槽位](#gui-槽位)
- [资源与模型](#资源与模型)
- [匠魂手册书页](#匠魂手册书页)
- [常见问题](#常见问题)
- [兼容性](#兼容性)
- [路线图](#路线图)
- [许可](#许可)

---

## 特性

- **零代码**：一个 JSON 文件定义一把工具，放在 `config/tinkersschema/tools/` 即可
- **五种工具类型**：剑、采集工具、弓、投掷武器、弹药
- **一等公民**：注册出的工具与匠魂原生工具行为一致，可被强化、修复、投入手册
- **可选能力**：横扫、耕地、草径、右键蓄力、剪羊毛，全部数据驱动
- **资源自由**：模型、贴图、语言文件可放在 config 目录，也可继续用资源包或 Resource Loader
- **零侵入**：不反射、不 Mixin、不改动上游注册

---

## 安装

1. 安装 Forge（对应 Minecraft 1.12.2）
2. 安装 [Tinkers' Construct 2](https://www.curseforge.com/minecraft/mc-mods/tinkers-construct)（必需前置）
3. 把 Tinkers' Schema 的 jar 放入 `mods/`
4. 启动一次游戏，会自动创建 `config/tinkersschema/tools/` 目录
5. 把你的 JSON 工具定义放进该目录，重启游戏

> **可选**：如果你想把资源放在 `.minecraft/resources/` 而不是 config 目录，需要安装 [Resource Loader](https://www.curseforge.com/minecraft/mc-mods/resource-loader)。两种布局可以同时存在。

---

## 快速开始

在 `config/tinkersschema/tools/` 新建一个 `my_sword.json`：

```json
{
  "id": "tinkersschema:my_sword",
  "tooltype": "sword",
  "station": "table",
  "categories": ["WEAPON"],
  "parts": [
    { "type": "handle", "item": "tconstruct:tool_rod" },
    { "type": "head",   "item": "tconstruct:sword_blade" }
  ],
  "abilities": {
    "sweep": { "radius": 1.0, "damageMultiplier": 0.33 }
  }
}
```

重启游戏，这把剑就会出现在工具站里。要让它显示名字和模型，还需要资源文件——见 [资源与模型](#资源与模型)。

---

## 工具类型

| `tooltype` | 上游基类 | 用途 |
|---|---|---|
| `sword` | `SwordCore` | 近战武器 |
| `harvest` | `AoeToolCore` | 带范围挖掘的采集工具 |
| `bow` | `BowCore` | 弓 |
| `thrown` | `ProjectileCore` | 投掷武器，自身耐久作为弹药消耗 |
| `ammo` | `ProjectileCore` | 独立弹药，可被发射器使用，不能徒手投掷 |

---

## 配置文件完整字段

### 顶层字段

| 字段 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `id` | 是 | — | 注册名，形如 `namespace:tool_name`；省略命名空间时使用 `tinkersschema` |
| `tooltype` | 是 | — | `sword` / `harvest` / `bow` / `thrown` / `ammo`（不区分大小写） |
| `parts` | 是 | — | 工具部件的有序列表，至少一项 |
| `station` | 否 | `table` | `table` = 工具站，`forge` = 工具锻造台 |
| `categories` | 否 | 空 | 分类数组，见下表 |
| `modifiers` | 否 | 上游默认 | 强化槽位数量，非负整数 |
| `traits` | 否 | 空 | 工具固有特性 ID 数组 |
| `traitColors` | 否 | 默认白 | 特性名到颜色名/十六进制的映射 |
| `guiSlots` | 否 | 自动布局 | 每个部件的槽位坐标，见 [GUI 槽位](#gui-槽位) |
| `repairParts` | 否 | `[1]` | 可用于修复的部件索引（从 0 开始），越界索引会被丢弃 |
| `repairModifiers` | 否 | 按部件 | 索引字符串到修复倍率的映射，如 `{ "0": 1.5 }` |
| `effectiveMaterials` | `harvest` | 空 | 可挖掘的方块材质名数组；为空则什么也挖不了，见 [部件类型](#部件类型) 中的材质表 |
| `harvestToolClass` | 否 | 无 | 挖掘工具类型，如 `pickaxe`、`axe`、`shovel` |
| `aoeRange` | 否 | `[1,1,1]` | 范围挖掘半径 `[宽,高,深]` |
| `ammo` | `bow` | 自动 | 可用弹药的物品 ID 数组；默认包含原版箭及所有 `ammo`/`thrown` 工具 |
| `crosshair` | 否 | `SQUARE` | 准星样式：`X`、`INVERSE`、`PLUS`、`T`、`SQUARE` |
| `projectile` | `thrown`/`ammo` | `shuriken` | 投射物实体：`shuriken`、`arrow`、`bolt` |
| `throwSpeed` | 否 | `2.1` | 投掷初速度 |
| `cooldown` | 否 | `4` | 投掷间隔（tick） |
| `durabilityPerAmmo` | 否 | `10` | 每次射击/投掷消耗的耐久 |
| `stats` | 否 | 见下表 | 数值属性 |
| `abilities` | 否 | 无 | 能力配置，见 [能力系统](#能力系统) |

**可用分类**：`TOOL`、`WEAPON`、`HARVEST`、`AOE`、`LAUNCHER`、`PROJECTILE`、`NO_MELEE`（不区分大小写，无效值被忽略）。

---

## 能力系统

能力是**按需启用**的：写了一个能力块就启用，没写就不启用。所有能力只在自制工具实例上生效，不给原版或其他匠魂内容带来任何开销。

### sweep — 横扫

`sword`、`harvest`、`bow`、`thrown`、`ammo` 全部可用。复用匠魂大剑（Broadsword）的判定：攻击冷却已恢复、落地、未疾跑、非坠落攻击、挥动幅度足够。额外目标被排除自身、主目标和同队实体，超过 3 格的实体不受影响。额外目标不触发强化、不额外扣耐久。

| 字段 | 默认值 | 说明 |
|---|---|---|
| `radius` | `1.0` | 主目标碰撞箱的水平扩张，上限 `8.0`；垂直扩张固定 `0.25`。`1.0` 与大剑完全一致 |
| `damageMultiplier` | `0.0` | `0.0` 造成固定 1 点伤害（与大剑相同）；大于 0 时按主伤害的该比例计算，上限 `1.0` |

### till / path — 耕地 / 草径

全部工具类型可用。右键方块时，`till` 把泥土/草方块/草径变为耕地，`path` 把草方块变为草径。方块转换委托给原版铁锄/铁铲，因此其他模组的锄与铲钩子依然生效；成功时触发匠魂的 `OnMattockHoe` / `OnShovelMakePath` 事件，每次使用扣 1 点耐久。

| 字段 | 默认值 | 说明 |
|---|---|---|
| `radius` | `1` | 点击方块周围额外转换的格数，上限 `4`；`0` 表示只处理点击的方块 |

> 两个能力同时配置时是**两次点击**：第一次把草变成草径，第二次把草径耕地。每次转换各扣 1 点耐久。

### rightClick — 右键蓄力

仅 `sword` 和 `harvest` 可用；`bow`、`thrown`、`ammo` 已有自己的右键行为，会静默忽略该配置。按住右键蓄力，松手释放效果。

- `lunge`：向前突进
- `slam`：射线命中前方实体，伤害基于工具实际攻击力，经过全部强化链（暴击、伤害修正、命中效果均生效），扣 1 点耐久，不使用攻击速度属性修正
- `boost`：落地时向前跃起

| 字段 | 默认值 | 说明 |
|---|---|---|
| `type` | — | `lunge` / `slam` / `boost`，其他值视为未启用 |
| `chargeTime` | `30` | 满蓄力所需 tick，上限 `72000` |
| `minCharge` | `5` | 触发效果所需最少 tick，上限为 `chargeTime` |
| `power` | `1.0` | 效果强度倍率，上限 `10.0` |
| `range` | `3.2` | `slam` 射线距离，上限 `16.0` |
| `cooldown` | `20` | 释放后的物品冷却 tick，上限 `600` |

### shear — 剪羊毛

仅 `sword` 和 `harvest` 可用。右键 `IShearable` 实体（如羊）收集掉落，使用工具的幸运附魔等级，扣 1 点耐久，并播放挥动与粒子效果。

```json
"abilities": {
  "sweep": { "radius": 1.0, "damageMultiplier": 0.33 },
  "till": { "radius": 1 },
  "path": { "radius": 1 },
  "rightClick": { "type": "lunge", "chargeTime": 20, "power": 1.0 },
  "shear": {}
}
```

---

## 部件类型

`parts` 每项的 `type` 决定该部件提供哪些强化属性槽位，`item` 必须是已注册的匠魂工具部件 ID。

| `type` | 展开的属性槽位 |
|---|---|
| `head` | `head` |
| `handle` | `handle` |
| `extra` | `extra` |
| `bowlimb` | `bow`、`head` |
| `bowstring` | `bowstring` |
| `arrowhead` | `head`、`projectile` |
| `arrowshaft` | `shaft` |
| `fletching` | `fletching` |

`type` 也支持直接写属性槽位名，或用逗号组合多个，例如 `"head,extra"`。未知名称会作为属性槽位 ID 原样使用。

**`effectiveMaterials` 可用材质名**（不区分大小写）：

`AIR`、`GRASS`、`GROUND`、`WOOD`、`ROCK`、`IRON`、`ANVIL`、`WATER`、`LAVA`、`LEAVES`、`PLANTS`、`VINE`、`SPONGE`、`CLOTH`、`FIRE`、`SAND`、`CIRCUITS`、`CARPET`、`GLASS`、`REDSTONE_LIGHT`、`TNT`、`CORAL`、`ICE`、`PACKED_ICE`、`SNOW`、`CRAFTED_SNOW`、`CACTUS`、`CLAY`、`GOURD`、`DRAGON_EGG`、`PORTAL`、`CAKE`、`WEB`、`PISTON`、`BARRIER`、`STRUCTURE_VOID`

---

## 数值字段 stats

所有字段都有合理默认值，可只写需要覆盖的项。

| 字段 | 默认值 | 说明 |
|---|---|---|
| `damagePotential` | `1.0` | 伤害潜力 |
| `attackSpeed` | `1.6` | 攻击速度 |
| `knockback` | `1.0` | 击退 |
| `bonusAttack` | `0.0` | 额外攻击力 |
| `attackMultiplier` | `1.0` | 攻击倍率 |
| `durabilityMultiplier` | `1.0` | 耐久倍率 |
| `repairModifier` | `1.0` | 默认修复倍率 |
| `miningSpeedModifier` | `1.0` | 挖掘速度倍率 |
| `damageCutoff` | `15.0` | 伤害阈值 |
| `drawSpeedMultiplier` | `1.0` | 拉弓速度倍率（`bow`） |
| `rangeMultiplier` | `1.0` | 射程倍率（`bow`） |
| `bonusDamageMultiplier` | `1.0` | 额外伤害倍率（`bow`） |
| `baseProjectileDamage` | `0.0` | 基础投射物伤害（`bow`） |
| `projectileDamageModifier` | `1.0` | 投射物伤害倍率（`bow`） |
| `baseInaccuracy` | `0.0` | 基础散布（`bow`） |
| `projectileSpeedMultiplier` | `1.0` | 投射物速度倍率（`bow`） |
| `drawMoveSpeed` | 未设置 | 拉弓时的移动速度修正，设置后生效 |

---

## GUI 槽位

`guiSlots` 按顺序对应每个部件。可用预设：`topleft`、`top`、`topright`、`left`、`center`、`middle`、`right`、`bottomleft`、`bottom`、`bottomright`；也可以直接写 `"x,y"` 坐标，如 `"14,60"`。未配置或无效值会使用自动布局。

---

## 资源与模型

资源路径以命名空间根目录为准。客户端会把 `config/tinkersschema/resources/` 挂载为资源包，因此命名空间目录位于 `config/tinkersschema/resources/assets/<namespace>/`。普通资源包与 Resource Loader 的 `resources/<namespace>/` 布局仍然有效。命名空间取自工具的 `id`，例如 `tinkersschema:pickaxe_axe` 读取 `assets/tinkersschema/`。

该文件夹在游戏启动时挂载，且是可选的：没有它时模组什么都不请求，资源仍来自其他资源包。请在启动前添加，创建后需重启。

```
config/tinkersschema/resources/assets/<namespace>/
├── lang/<locale>.lang                     工具名与描述
├── models/item/tools/<name>.tcon.json     分层工具模型
├── models/item/tools/<name>.mod.json      强化覆盖贴图映射（可选）
└── textures/items/tools/<name>/<layer>.png  灰度贴图（16×16）
```

语言键由工具 ID 推导：`item.<namespace>.<name>.name` 与 `item.<namespace>.<name>.desc`。

贴图是灰度图，匠魂 2 在渲染时按材料着色。

### 强化覆盖贴图

匠魂 2 按工具名索引强化贴图，而内置表里只有原版工具，自定义工具名匹配不到。在模型旁放同名 `.mod.json` 可提供映射，例如 `pickaxe_axe.mod.json`：

```json
{
  "textures": {
    "sharpness": "tconstruct:items/pickaxe/mod_sharpness",
    "diamond": "tconstruct:items/pickaxe/mod_diamond"
  }
}
```

键是强化 ID，值是叠加在工具模型上的贴图。复用模型所基于的原版工具的贴图可保持 UV 对齐。未列出的强化不渲染覆盖层；该文件只在工具模型烘焙时读取。

---

## 匠魂手册书页

把书页放到 `assets/<namespace>/book/`，模组会在检测到工具时自动注册手册仓库。目录结构：

```
assets/tinkersschema/book/
├── index.json
├── sections/tools.json
└── <lang>/tools/<tool_name>.json
```

`index.json` 指向章节，`sections/tools.json` 列出工具页，`<lang>/tools/<name>.json` 是具体的工具页面（沿用匠魂 2 的书页格式）。`<lang>` 如 `en_us`、`zh_cn`。

---

## 常见问题

**为什么工具没有名字/是紫色黑块？**
缺少资源文件。按 [资源与模型](#资源与模型) 添加 `.tcon.json`、贴图和 `.lang` 文件，然后重启。

**为什么采集工具挖不了东西？**
`harvest` 类型必须配置 `effectiveMaterials`，否则可挖掘材质为空集合，什么也挖不了。同时确认 `harvestToolClass` 与你的部件属性匹配。

**为什么横扫没有触发？**
横扫沿用大剑判定：需要攻击冷却恢复、落地、未疾跑、非坠落攻击、挥动幅度足够。确认主目标攻击命中。

**为什么右键蓄力在弓/投掷武器上无效？**
这些类型已有自己的右键行为（拉弓、投掷），设计上不支持 `rightClick`，配置会被静默忽略。文档所列支持范围仅为 `sword` 和 `harvest`。

**为什么同时配了耕地和草径，一次点击只变草径？**
这是设计行为：第一次点击草变草径，第二次点击草径变耕地。

**能否用附魔/强化影响 slam 伤害？**
可以。`slam` 伤害经过完整的强化链：暴击、强化伤害修正、命中效果与命中后效果都会生效。

---

## 兼容性

- **必需**：Tinkers' Construct 2（1.12.2）
- **可选**：Resource Loader（仅当资源放在 `.minecraft/resources/` 时需要）
- 与其他模组的锄/铲钩子兼容（委托原版铁锄/铁铲）
- 与 `IShearable` 实体兼容，其他模组注册的可剪实体同样有效
- 不修改任何匠魂原版工具或内容，不注入全局事件监听器

---

## 路线图

- 下一步：支持从 JSON 注册自定义工具部件；目前只能使用匠魂原版部件
- 不计划支持护甲：匠魂 2 在 1.12.2 没有护甲系统

---

## 许可

模组代码使用 MIT 协议。ForgeDevEnv 模板由 CleanroomMC 提供，保留其各自的 MIT 协议。
