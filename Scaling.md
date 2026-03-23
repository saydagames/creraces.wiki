# Scaling Values

The Scaling system allows numeric parameters (damage, duration, radius, etc.) to dynamically change based on player or target attributes.

## Basic Formula

The engine calculates the final value using the following logic:
`Final Value = base + (Stat_1 * Factor_1) + (Stat_2 * Factor_2) + ...`

> [!NOTE]
> Scaling Values follow the global [[Engine Formatting Standards|Home]] standards.

---

## JSON Formats

Many properties in the engine (damage, duration, radius) use the `ScalingValue` system. This allows values to change dynamically based on player attributes, resource levels, or target stats.

### Simple Number (Double)

A fixed value.

```json
"radius": 5.0
```

### Stat Key (String)

Inherits the value of the specified stat directly (factor = 1.0).

```json
"power": "ap"
```

### Complex Object

Allows for base values, multipliers, and multiple scaling components.

```json
"damage": {
  "base": 5.0,
  "scales_with": "ap",
  "factor": 1.5,
  "use_target": false,
  "scaling": {
    "max_hp": 0.1,
    "target_armor": -0.5
  }
}
```

- **`use_target`**: (Boolean) If `true`, the `scales_with` stat is evaluated for the target entity instead of the player.

### Advanced Math & Bounding

You can apply mathematical operations and bounds to the final calculated value.

```json
"damage": {
  "base": 10.0,
  "scales_with": "ap",
  "math": "sqrt",
  "min": 1.0,
  "max": 50.0
}
```

- **`math`**: (Optional) Operation applied to the final result of the calculation.
  - `round`: Rounds to the nearest integer.
  - `floor`: Rounds down.
  - `ceil`: Rounds up.
  - `sqrt`: Square root.
  - `abs`: Absolute value.
- **`min`**: (Optional) Minimum allowed value.
- **`max`**: (Optional) Maximum allowed value.

---

## Available Stat Keys

For a full list of available RPG stats (AP, AD, AH, etc.) and how they resolve across libraries, see the dedicated **[[Attributes]]** page.

### RPG Shorthands

The following shortcuts are available and resolve to player attributes:
- `ap`: Ability Power
- `ad`: Attack Damage
- `ah` / `haste`: Ability Haste (Capped at `40.0`)
- `crit` / `cr`: Crit Rate
- `pen`: Armor Penetration
- `hp` / `health`: Current health
- `max_hp` / `max_health`: Maximum health
- `armor`: Defense value
- `mr` / `movement` / `speed`: Movement speed

### Dynamic Resources (`var:`)

Check current resource levels:
- `var:mana`, `var:energy`, `var:grit`, `var:rage`, `var:karma`, `var:soul`, `var:stacks`, `var:coins`

### Persistent States (`state:`)

Check the numeric value of a persistent state variable:
- `state:<id>`: Replaces with the current numeric value of a persistent state. Use `state:self` inside an ability to reference its own state. Example: `state:creraces:ability_name`.
  - **Context**: Only works within actions/traits executed by an `Ability`.

### Persistent Customization (`custom:`)

Pull values from persistent player choices:
- `custom:strength_level`: Evaluates a numeric customization choice.

---

## Additional Scaling Components

Inside the complex object, you can add multiple scales using either the `scaling` map or the `scales` array.

- **`scaling` (Map)**: `{"stat_key": factor}`
- **`scales` (Array)**: `[{"stat": "key", "factor": 1.0, "use_target": true}]`
- **Loose Keys**: Any additional key in the root of the scaling object (except `base`, `factor`, etc.) that contains a number is treated as a scaling component.

- **`use_target`**: (Boolean) When used inside a `scales` array element, evaluation swaps to the target for that specific component.

> [!TIP]
> **Attribute Fallback**: Any namespaced ID (e.g., `minecraft:generic.luck`) can be used as a stat key. If the engine doesn't recognize a shortcut, it will attempt to find a registered Attribute with that ID.
> **Note**: Percent-based attributes (like Crit Rate or Luck) are automatically multiplied by 100 for consistency in JSON files.
