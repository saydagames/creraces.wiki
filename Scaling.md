# Scaling Values

The Scaling system allows numeric parameters (damage, duration, etc.) to change dynamically based on player stats, resources, or world conditions.

## Basic Formula

The engine resolves the final scalar using a **linear summation model**:
`V_final = Base + (PrimaryStat * Factor) + Σ (Stat_i * Factor_i)`
where each `Stat_i` is a resolved attribute or internal state variable.

> [!NOTE]
> Scaling Values follow the global [[Engine Formatting Standards|Home]] standards.

---

## JSON Formats

Scaling scalars are defined via three distinct resolution patterns:

### 1. Constant (Double)
A fixed, non-scaling value.
```json
"radius": 5.0
```

### 2. Stat Shortcut (String)
Directly inherits the value of a specific stat (equivalent to a base of 0 and factor of 1.0).
```json
"damage": "creraces:ap"
```

### 3. Scaling Object
The primary object for multi-source scaling and clamping.
```json
"damage": {
  "base": 5.0,
  "scales_with": "creraces:ap",
  "factor": 1.5,
  "use_target": false,
  "scaling": {
    "creraces:max_health": 0.1,
    "minecraft:generic.armor": -0.5
  },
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
| `factor` | Double | Multiplier applied to the `scales_with` stat. Default: `1.0`. |
| `use_target` | Boolean | If `true`, evaluates the primary stat on the target instead of the player. |
| `scaling` | Map | A collection of extra stats and their factors: `{"stat": factor}`. |
| `scales` | Array | A list of explicit scaling components: `[{"stat": "ap", "factor": 1.0, "use_target": true}]`. |
| `math` | String | Operation applied to the *final* result: `round`, `floor`, `ceil`, `sqrt`, `abs`. |
| `min` / `max` | Double | Clamps the final value within this range. |

---

### Inferred Attribute Mapping & Nomenclature Prefixes
The engine supports several categories of state-resolution. Unprefixed keys default to standard `minecraft:attribute` registry lookups.

### RPG Attributes
These keys resolve to specialized attributes from the CreRaces engine.
- `creraces:ap` / `creraces:ability_power`: Magic scaling.
- `creraces:ad` / `creraces:attack_damage`: Physical scaling.
- `creraces:ah` / `creraces:ability_haste`: Cooldown reduction (Capped at `40.0`).
- `creraces:crit` / `creraces:crit_rate`: Critical hit probability.
- `creraces:armor_shred`: Penetration value.
- `creraces:health`: Current health of the entity.
- `creraces:max_health`: Maximum health of the entity.

> [!TIP]
> **Percent Normalization**: Attributes that represent percentages (like Crit Rate or Luck) are automatically multiplied by 100 before being used in the formula.

### Dynamic Resources (`var:`)
Resolves to the player's current internal resource levels.
- `var:mana`, `var:energy`, `var:grit`, `var:rage`, `var:karma`, `var:soul`, `var:coins`, `var:passive_cd`.
- `var:pos_x`, `var:pos_y`, `var:pos_z`: Universal block coordinates (Equivalent to `set_state`'s `BLOCK_X/Y/Z` modes).
- `var:player_x`, `var:player_y`, `var:player_z`: Universal player coordinates (Equivalent to `set_state`'s `POS_X/Y/Z` modes).
- `var:target_x`, `var:target_y`, `var:target_z`: Universal target coordinates (Equivalent to `set_state`'s `TARGET_X/Y/Z` modes).
- `var:gstate`: Returns the numeric index of the player's current cosmetic gender state.
- `var:level`: Returns the level (1-5) of the currently executing ability or the ability in the provided slot context.

### Persistent States (`state:`)
Reference the numeric value of an ability's or race's persistent state variable (Doubles).
- `state:self`: References the persistent state of the ability currently executing the action.
- `state:<key>`: References a specific persistent state (e.g., `state:stacks`).
- **Namespace**: If no colon is provided, it defaults to `creraces:`. Example: `state:stacks` -> `state:creraces:stacks`.

### Customization Variables (`custom:`)
Pull numeric values from the player's persistent customization choices.
- `custom:<key>`: Replaces with the value stored in the customization key (parsed as a Double).

### Race Metadata (`race:`)
Reads numeric fields from the player's **active race** JSON (resolved via `RaceRegistry`). Returns `0.0` if the race or field is missing.
- `race:respawn_x` / `race:respawn_y` / `race:respawn_z`: Components of `creraces:respawn_pos` on the active race. See [[Races#dimensional-spawn]].
- **Usage**: Commonly paired with `creraces:teleport` coordinates (e.g. `"x": "race:respawn_x"`). Dimension is still set via the action's `dimension` string.

### Configuration Values (`config:`)
Directly reads a value from the server's global configuration (`CreRacesConfig`).
- `config:<FIELD_NAME>`: Replaces with the numeric or boolean value of the configuration field.
- **Reference**: See **[[Global Configuration]]** for a full list of available fields like `MAX_RAT_TUNNELS`.

### Status Effects (`effect()`)
Fetches metadata about a specific status effect currently active on the entity.
- **Syntax**: `effect(id, property)`
- **Properties**:
  - `duration`: Remaining ticks of the effect (e.g., `240.0`).
  - `amplifier`: The raw internal amplifier value (e.g., `0.0` for Level I, `1.0` for Level II).
  - `visible`: Returns `1.0` if particles are shown, `0.0` if hidden.
  - `ambient`: Returns `1.0` if the effect is from an ambient source (like a beacon).
- **Example**: `effect(minecraft:weakness, duration)` returns the ticks remaining for Weakness.
- **Namespace**: If no colon is provided, it defaults to `minecraft:`. Example: `effect(poison, level)` -> `effect(minecraft:poison, level)`.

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
*For logic tests using these values, see [[Conditions]].*
