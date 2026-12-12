<div align="center">

[![中文](https://img.shields.io/badge/语言-中文-blue?style=for-the-badge)](./Ranged-Ammo) [![English](https://img.shields.io/badge/Language-English-green?style=for-the-badge)](./Ranged-Ammo-EN)

# Ranged & Ammo Tools

[← Overview](./Home-EN) · [← Melee & Harvest](./Melee-Harvest-EN) · [Abilities →](./Abilities-EN)

</div>

This section covers `bow`, `thrown`, and `ammo`. Shared fields are in the [Overview](./Home-EN).

---

## bow — Bows

Use `bowlimb` (limbs), `bowstring` (string), and `extra` (bindings).

### Example: Clockwork Bow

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

### Type-specific fields

| Field | Default | Description |
|---|---|---|
| `ammo` | automatic | Ammo item IDs. If omitted, includes vanilla arrows plus every `ammo`/`thrown` tool from this mod |
| `crosshair` | `SQUARE` | Crosshair style: `X`, `INVERSE`, `PLUS`, `T`, `SQUARE` |

### Type-specific stats (in `stats`)

| Field | Default | Description |
|---|---|---|
| `drawSpeedMultiplier` | `1.0` | Draw speed |
| `rangeMultiplier` | `1.0` | Range |
| `baseProjectileDamage` | `0.0` | Base arrow damage |
| `projectileDamageModifier` | `1.0` | Arrow damage multiplier |
| `baseInaccuracy` | `0.0` | Inaccuracy |
| `projectileSpeedMultiplier` | `1.0` | Arrow speed |
| `drawMoveSpeed` | unset | Movement speed modifier while drawing |

---

## thrown — Throwing Weapons

The weapon itself is the ammo: each throw consumes its own durability.

### Example: Throwing Knife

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

### Type-specific fields

| Field | Default | Description |
|---|---|---|
| `projectile` | `shuriken` | Projectile appearance: `shuriken`, `arrow`, `bolt` |
| `throwSpeed` | `2.1` | Throw speed |
| `cooldown` | `4` | Ticks between throws (20 ticks = 1 second) |
| `durabilityPerAmmo` | `10` | Durability consumed per throw |

> `thrown` tools are also added to bows' default ammo list, so they can be fired from a bow.

---

## ammo — Ammunition

Standalone ammo fired by bows. It **cannot be thrown by hand**.

### Example: Broadhead Arrow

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

### Type-specific fields

| Field | Default | Description |
|---|---|---|
| `projectile` | `shuriken` | Projectile appearance: `shuriken`, `arrow`, `bolt` |
| `durabilityPerAmmo` | `10` | Durability consumed per shot |

---

## Crosshair and Models

Bows can change their crosshair with `crosshair`. Models, textures, and language files work the same way as melee tools — see [Overview · File Layout](./Home-EN#file-layout) and [Melee & Harvest · Name and Model](./Melee-Harvest-EN#name-and-model).

> [!NOTE]
> Bows and thrown weapons have their own right-click actions (drawing, throwing), so they don't support the `rightClick` charged ability.
