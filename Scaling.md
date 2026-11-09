# Scaling Values

The Scaling system allows numeric parameters (damage, duration, etc.) to change dynamically based on player stats, resources, or world conditions.

## Basic Formula

The engine resolves the final scalar using a **linear summation model**:
`V_final = Base + Σ (Stat_i * Factor_i)`
where each `Stat_i` is a resolved attribute or internal state variable, and each `Factor_i` can itself be a scaling value (so two stats can be multiplied).

> [!NOTE]
> Scaling Values follow the global [[Engine Formatting Standards|Home]] standards.

---

## JSON Formats

### 1. Constant (Double)
A fixed, non-scaling value.
```json
"radius": 5.0
```

### 2. Stat Shortcut (String)
Directly inherits the value of a specific stat (equivalent to a base of 0 and factor of 1.0).
```json
"damage": "creraces:ability_power"
```

### 3. Scaling Object
The primary object for multi-source scaling and clamping.
```json
"damage": {
  "base": 5.0,
  "scales_with": "creraces:ability_power",
  "factor": 1.5,
  "scales": [
    { "stat": "minecraft:generic.max_health", "entity": "target", "factor": 0.1 },
    { "stat": "effect(creraces:rat_venom, amplifier)", "entity": "target", "factor": { "base": 1, "scales_with": "creraces:ability_power", "factor": 0.01 } }
  ],
  "math": "round",
  "min": 0.0,
  "max": 100.0
}
```

---

## Configuration Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `base` | Double | The starting value before any scaling is applied. |
| `scales_with` | String | The primary stat key to scale from. |
| `factor` | Scaling | Multiplier applied to the `scales_with` stat. Default: `1.0`. |
| `entity` | String | `self` or `target`: whose stat `scales_with` reads. A `target` term adds nothing when there is no target. Default: `self`. |
| `scales` | Array | More terms: `[{ "stat": "...", "factor": ..., "entity": "..." }]`. `factor` defaults to `1.0` and may be a scaling value. |
| `math` | String | Operation applied to the *final* result: `round`, `floor`, `ceil`, `sqrt`, `abs`. |
| `min` / `max` | Double | Clamps the final value within this range. |

Any other key in the object is reported as unknown, so a typo shows up in the log instead of quietly reading as `0`.

---

### Inferred Attribute Mapping & Nomenclature Prefixes
The engine supports several categories of state-resolution. Keys are lowercased before lookup. Any key that matches none of the prefixes below is looked up as an attribute ID (e.g. `minecraft:generic.armor`, `minecraft:generic.max_health`); unprefixed keys default to the `minecraft` namespace. Unknown attributes resolve to `0` and are reported once at load time.

### RPG Attributes
Attributes are written with their full ID, the same one `attribute_modifier` uses. When Apothic Attributes is installed, the CreRaces ones read its equivalent instead.
- `creraces:ability_power`: Magic scaling.
- `creraces:attack_damage`: Physical scaling (a separate stat from `minecraft:generic.attack_damage`).
- `creraces:ability_haste`: Cooldown reduction, capped at the `ABILITY_HASTE_CAP` config value (default `40.0`).
- `creraces:crit_rate`: Critical strike chance, in percent.
- `creraces:crit_damage`: Critical strike damage multiplier (`1.5` = 150%).
- `creraces:armor_shred`: Penetration value.

> [!TIP]
> **Percent Normalization**: Attributes stored as a 0-1 fraction are multiplied by 100 before being used in the formula. This covers `creraces:crit_rate`, `creraces:armor_shred` and, when Apothic Attributes is installed, its percentage attributes (`crit_chance`, `cooldown_reduction`, `life_steal`, `dodge_chance`, and similar).

### Resources (`resource:`)
The same names `modify_value` uses: `resource:mana`, `energy`, `grit`, `rage`, `soul`, `karma`, `coins`, `passive_cd`, `gstate` (read-only; 0 masculine, 1 feminine), `health`, `air`, `food`, `saturation`.

### States, Cooldowns and Ability Levels (`state:`, `cooldown:`, `ability_level:`)
A player's per-ID numbers, `0` for other entities. Each takes an ID or `self` (the casting ability: the one in the triggering slot, or the active ability).
- `state:<id>`: A persistent state, e.g. `state:stacks`.
- `cooldown:<id>`: Ticks left on a cooldown, e.g. `cooldown:dash`.
- `ability_level:<id>`: An ability's level, e.g. `ability_level:self`.
- **Namespace**: If no colon is provided, it defaults to `creraces:`. Example: `state:stacks` -> `state:creraces:stacks`.

### Flags (`flag:`)
`flag:<flag>` reads `1` while one of the [[Conditions]] `flag` flags is set, else `0`: `in_spirit_realm`, `spirit`, `mini_build`, `tiny`, `morphed`. E.g. `{ "base": 1, "scales_with": "flag:morphed", "factor": -1 }` is `1`, or `0` while morphed.

### Customization Variables (`custom:`)
Pull numeric values from the player's persistent customization choices.
- `custom:<customization>`: The value stored in that customization, parsed as a number (`0` when it isn't one).

### Race Metadata (`race:`)
Reads numeric fields from the player's **active race** JSON (resolved via `RaceRegistry`). Returns `0.0` if the race or field is missing.
- `race:respawn_x` / `race:respawn_y` / `race:respawn_z`: Components of `creraces:respawn_pos` on the active race. See [[Races#dimensional-spawn]].

### Configuration Values (`config:`)
Directly reads a value from the server's global configuration (`CreRacesConfig`).
- `config:<FIELD_NAME>`: Replaces with the numeric or boolean value of the configuration field.
- **Reference**: See **[[Configuration]]** for a full list of available fields like `MAX_RAT_TUNNELS`.

### Events (`event:`)
Read the event that triggered the running trait. `0` outside such an event.
- `event:damage`: The damage of an `on_hit`, `on_hurt` or `damage_multiplier`, or of a projectile's `on_hit`.
- `event:fall_distance`: How far the player fell, in `on_land`.
- `event:item_count`: The stack size of an `on_item_pickup` or `item_interaction` item.

### Other Values
- `random`: A random number from 0 up to (not including) 1, new every time. `{ "base": 3, "scales_with": "random", "factor": 3, "math": "floor" }` is 3, 4 or 5.

### Functions
- `effect(id, property)`: An active effect's `duration`, `amplifier`, `visible` (1/0) or `ambient` (1/0). `0` when absent. Namespace defaults to `minecraft:`.
- `enchantment(id, slot)`: The best level of an enchantment in an item slot (`mainhand`, `armor`, `any`, ...).
- `position(from, axis)`: A coordinate (`x`, `y`, `z`) of `self`, `target`, `block` or `look` (see [[Positions]]). Blocks give whole numbers, entities their exact position; add `"math": "floor"` to turn an entity position into a block coordinate.

---

## Pehkui Scale Fields (`creraces:scale`)

When a race definition includes a `creraces:scale` block, each sub-field accepts any [[Scaling]] format (constant, stat shortcut, or scaling object). All fields default to `1.0` (no change from vanilla).

```json
"creraces:scale": {
  "base": 0.8,
  "hitbox_width": 0.8,
  "hitbox_height": 0.8,
  "eye_height": 0.8,
  "motion": 1.1
}
```

| Field | Pehkui Scale Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `base` | `BASE` | `1.0` | Master multiplier applied on top of all other Pehkui sub-scales. |
| `width` | `WIDTH` | `1.0` | Visual model width. |
| `height` | `HEIGHT` | `1.0` | Visual model height. |
| `hitbox_width` | `HITBOX_WIDTH` | `1.0` | Collision box width. |
| `hitbox_height` | `HITBOX_HEIGHT` | `1.0` | Collision box height. |
| `eye_height` | `EYE_HEIGHT` | `1.0` | Camera / eye position height. |
| `reach` | `REACH` | `1.0` | Block and entity interaction reach. |
| `mining_speed` | `MINING_SPEED` | `1.0` | Mining speed multiplier. |
| `motion` | `MOTION` | `1.0` | General movement speed multiplier. |
| `step_height` | `STEP_HEIGHT` | `1.0` | Maximum step-up height without jumping. |
| `jump_height` | `JUMP_HEIGHT` | `1.0` | Jump force multiplier. |
| `knockback` | `KNOCKBACK` | `1.0` | Knockback received/applied multiplier. |
| `fall_speed` | `FALL_SPEED` | `1.0` | Falling speed multiplier. |

> [!NOTE]
> `base` is a master multiplier that compounds with all other sub-scales. Setting only `base` is the simplest way to uniformly resize a race. Set individual sub-fields to decouple visual size from hitbox or movement.

---

## Pro-Tip: Recursive State-Based Scaling

If you want a race's size to change only when an ability is active, you can use a **dynamic scale** in your `race.json`. 

By referencing the ability's `state:` and using a **base** of 1.0 with a **factor** of `-0.6`, you can shrink a Kitsune to a height of 0.4 whenever their `fox_form` state is `1.0`.

```json
"creraces:scale": {
  "hitbox_height": {
    "base": 1.0,
    "scales_with": "state:fox_form",
    "factor": -0.6
  }
}
```

This ensures that the engine's periodic refreshes correctly maintain the size as long as the state is active.

---
*For logic tests using these values, see [[Conditions]]. For non-numeric (string/uuid/boolean) values, see [[Data-Values]].*
