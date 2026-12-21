# Scaling Values

Numbers in JSON can read player stats, resources and world state.

## Basic Formula

The result is the `base` plus each stat multiplied by its `factor`. A `factor` can itself be a scaling value.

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
| `math` | String / Array | Operation applied to the summed result: `round`, `floor`, `ceil`, `sqrt`, `abs`. A list applies several in order, e.g. `["sqrt", "floor"]`. |
| `min` / `max` | Double | Clamps the final value within this range. |

---

### Stats
A stat is one of the prefixes below, or an attribute ID (`minecraft:generic.armor`; no namespace means `minecraft`). Unknown attributes read as `0`.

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
The same names `modify_value` uses: `resource:mana`, `energy`, `grit`, `rage`, `soul`, `karma`, `coins`, `faith`, `passive_cd`, `gstate` (read-only; the appearance the player shows, 0 masculine, 1 feminine), `health`, `air`, `food`, `saturation`, `exhaustion` (0 to 40; every 4 points cost a point of saturation, then food), `fire_ticks`, `frozen_ticks`.

### States, Cooldowns and Ability Levels (`state:`, `cooldown:`, `ability_level:`)
A player's per-ID numbers, `0` for other entities. Each takes an ID or `self` (the casting ability: the one in the triggering slot, or the active ability).
- `state:<id>`: A persistent state, e.g. `state:stacks`.
- `total_state:<id>`: The state plus what each of the player's loaded [[split bodies|Actions]] carries, e.g. `total_state:mass`. Takes no `self`.
- `cooldown:<id>`: Ticks left on a cooldown, e.g. `cooldown:dash`.
- `ability_level:<id>`: An ability's level, e.g. `ability_level:self`.
- **Namespace**: If no colon is provided, it defaults to `creraces:`. Example: `state:stacks` -> `state:creraces:stacks`.

### Entity Sets (`entity_set:`)
`entity_set:<set>` reads how many entities the player's entity set holds (see `modify_entity_set` in [[Actions]]), `0` for other entities.

### Flags (`flag:`)
`flag:<flag>` reads `1` while one of the [[Conditions]] `flag` flags is set, else `0`: `in_spirit_realm`, `spirit`, `mini_build`, `mini_build_full_scale`, `large_build`, `mini`, `large`, `morphed`. E.g. `{ "base": 1, "scales_with": "flag:morphed", "factor": -1 }` is `1`, or `0` while morphed.

### Customization Variables (`custom:`)
- `custom:<customization>`: The value stored in that customization, parsed as a number (`0` when it isn't one).

### Race Metadata (`race:`)
A number about the player's race. `0` if missing.
- `race:age`: Days lived as the current race while online. Kept through death, reset by a race change.
- `race:faith_rank`: The player's place by faith among players of their race seen within `FAITH_RANK_INACTIVE_DAYS`, `1` being the most faithful; ties share a place. `0` if the race has no `creraces:faith`, and always `0` on the client.
- `race:respawn_x` / `race:respawn_y` / `race:respawn_z`: Components of `creraces:respawn_pos` on the active race. See [[Races#dimensional-spawn]].

### Configuration Values (`config:`)
Reads a server config value.
- `config:<FIELD_NAME>`: See [[Configuration]].

### Events (`event:`)
Read the event that triggered the running trait. `0` outside such an event.
- `event:damage`: The damage of an `on_hit`, `on_hurt` or `damage_multiplier`, or of a projectile's `on_hit`.
- `event:fall_distance`: How far the player fell, in `on_land`.
- `event:item_count`: The stack size of an `on_item_pickup` or `item_interaction` item.

### Other Values
- `random`: A random number from 0 up to (not including) 1, new every time. `{ "base": 3, "scales_with": "random", "factor": 3, "math": "floor" }` is 3, 4 or 5.
- `light_level`: The light level at the entity's eyes, 0 to 15.
- `brightness`: How bright it looks there, 0 to 1, as vanilla works it out from the light level and the dimension's ambient light.
- `experience_level` / `experience_points`: The player's experience level / total points.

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

---

## Example: Size From a State

A Kitsune at height 0.4 while `fox_form` is `1`:

```json
"creraces:scale": {
  "hitbox_height": {
    "base": 1.0,
    "scales_with": "state:fox_form",
    "factor": -0.6
  }
}
```

---
*For logic tests using these values, see [[Conditions]]. For non-numeric (string/uuid/boolean) values, see [[Data-Values]].*
