# Customization & Integration

The Customization system bridges player choices (via the `Mirror GUI`) and persistent script data with the engine's core logic. It allows for dynamic visual states, coordinate tracking, and color-coded transformations.

> [!NOTE]
> All customization root keys in a Race JSON (like `creraces:customization` and `creraces:race_defaults`) MUST be prefixed as per the [[Engine Formatting Standards|Home]].

---

## Placeholders

Placeholders allow you to inject player-defined values into text, resource paths, or action parameters. They are primarily used in **Race Metadata**, **Addons**, and **Morphs**.

### Universal Syntax
Wrap any customization key in curly braces: `{key}`.

| Placeholder | Resolution | Source |
| :--- | :--- | :--- |
| `{race}` | `creraces:human`, etc. | Player's current Race ID |
| `{gstate}` | `0` or `1` | Gender state (0=Male, 1=Female) |
| `{gender}` | `male` or `female` | Human-readable gender string |
| `{any_key}` | `blue`, `1.5`, etc. | Value stored in the customization map |

### Example: Dynamic Morph
Morph into an entity variant based on the player's chosen color:
```json
{
  "type": "creraces:morph",
  "entity_type": "twilight_lib:{color}_fox"
}
```
If the player's `color` customization is `silver`, the engine resolves this to `twilight_lib:silver_fox`.

---

## Integration with Logic

The `custom:` prefix allows scaling and conditions to interact with persistent player data.

### 1. Scaling Logic
Reference a custom numeric value in any [[Scaling]] block:
```json
"power": {
  "base": 0.0,
  "scales_with": "custom:stored_energy",
  "factor": 1.0
}
```
> [!TIP]
> **Persistent States**: For purely numerical variables (like ability stacks or energy counters), it is recommended to use the `state:` prefix instead. See [[Scaling]] for details.

> [!TIP]
> You can also use `var:gstate` to scale values based on the player's gender state (0 or 1).

### 2. Condition Logic
Check the current value of a customization key or special variable using `creraces:customization_equals`:
```json
{
  "type": "creraces:customization_equals",
  "id": "race",
  "values": ["creraces:human", "creraces:elf"]
}
```

---

## Modifying Data

Use the `creraces:set_customization` action to save data mid-game. This is powerful for tracking coordinates, dimensions, or custom counters.

### Action Parameters
- `key`: The customization ID to save to.
- `value`: Static value (used if mode is `STATIC`).
- `mode`: The source of the new value.
- `offset_x/y/z`: optional [[Scaling]] applied to positions.

| Mode | Description |
| :--- | :--- |
| `STATIC` | Saves the literal string provided in `value`. |
| `POS_X/Y/Z` | Saves the player's current coordinate. |
| `POS_DIM` | Saves the player's current dimension (e.g., `minecraft:overworld`). |
| `BLOCK_X/Y/Z` | Saves the player's current block position (integer). |
| `TARGET_X/Y/Z` | Saves the coordinate of the entity being interacted with. |
| `TARGET_BLOCK_X/Y/Z` | Saves the position of the block being interacted with. |
| `TARGET_BLOCK_DIM` | Saves the dimension of the block being interacted with. |
| `REMOVE` | Deletes the customization key from the player. |

---

## Global Defaults (`creraces:race_defaults`)

Define default values for customizations that vary by race. This object is defined at the **top level** of a race JSON.

```json
{
  "creraces:race_defaults": {
    "creraces:spring_fairy": {
      "fairy_color": "#FF99FF"
    },
    "creraces:summer_fairy": {
      "fairy_color": "#FFFF99"
    }
  }
}
```
When a player selects `creraces:spring_fairy`, the engine automatically sets their `fairy_color` to `#FF99FF` unless they have already manually customized it.

---
*For logic filters using these values, see [[Conditions]].*


