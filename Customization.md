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

## Defining Customization Options

Customization options are declared in the `creraces:customization` array of a race JSON. Each entry is a JSON object that defines one player-configurable value, how it appears in the Mirror GUI, and how it maps to cosmetic addons.

### Entry Fields

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | String | `"unknown"` | The key used in placeholders (`{id}`) and `custom:` references. Must be unique within the race. |
| `type` | String | `"property"` | Option type. See types table below. |
| `options` | Array\<String\> | `[]` | Allowed values. If empty, the Mirror shows a free-text field; if populated, it shows a cycle button. |
| `defaultValue` / `default` | String | `""` | Value used before the player has customized this option. Either spelling is accepted. |
| `hidden` | Boolean | `false` | If `true`, the option is invisible in the Mirror GUI but still readable by placeholders and logic. Useful for engine-managed keys. |
| `addonId` | String | `null` | A single Twilight Lib addon ID that is always activated when this customization is applied. If `type` is `tint`, the current value is applied as a hex tint to this addon. |
| `addon_data` | Object | `null` | Maps option values to one or more addon IDs. The preferred way to drive cosmetics. See below. Also accepted as `addons`. |
| `race_defaults` / `creraces:race_defaults` | Object | `{}` | Per-race overrides for this entry's default value. Keys are race IDs, values are default strings. Merged with the top-level `creraces:race_defaults` block. |

### Option Types

| Type | Behaviour |
| :--- | :--- |
| `property` | General-purpose string value. No automatic cosmetic side-effect. |
| `tint` | Treats the value as a hex color string (`#RRGGBB`) and applies it as a tint to the addon referenced by `addonId`. |

### Example: Cycle Cosmetic Option

```json
{
  "creraces:customization": [
    {
      "id": "tail_style",
      "type": "property",
      "options": ["fluffy", "thin", "none"],
      "defaultValue": "fluffy",
      "addon_data": {
        "fluffy": "twilight_lib:fluffy_tail",
        "thin":   "twilight_lib:thin_tail"
      }
    }
  ]
}
```
When the player selects `thin`, the engine activates `twilight_lib:thin_tail`. The `"none"` option has no entry in `addon_data`, so no addon is activated.

### Example: Tint Option

```json
{
  "id": "fur_color",
  "type": "tint",
  "defaultValue": "#CC8844",
  "addonId": "twilight_lib:wolf_fur"
}
```
The addon `twilight_lib:wolf_fur` is always activated, and the hex value stored in `fur_color` is applied as its color tint.

### The `addon_data` Object

Each key in `addon_data` is a possible option value. Its value can be:

- **A string** — the addon ID to activate directly.
- **An array** — a list of strings or condition-gated objects evaluated in order; the first passing entry wins.
- **A condition object** — `{ "condition": {...}, "id": "addon_id", "tint": "{fur_color}" }` activates the addon only if the condition passes and optionally applies a tint.
- **A `pattern` key** — `"pattern": "twilight_lib:{self}_tail"` replaces `{self}` with the current option value to construct the addon ID dynamically.

```json
"addon_data": {
  "pattern": "twilight_lib:{self}_wings"
}
```
If the player's choice is `angel`, this resolves to `twilight_lib:angel_wings`.

---
*For logic filters using these values, see [[Conditions]].*

---

## Defining Entries (`creraces:customization`)

`creraces:customization` is a JSON array at the top level of a race JSON. Each element defines one customization slot — a named value stored on the player that can drive cosmetics, scaling, and conditions.

### Entry Fields

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | string | `"unknown"` | Unique key for this entry. Stored in the player's data and used as the `{id}` placeholder. |
| `type` | string | `"property"` | `"property"` for a generic string value. `"tint"` for a hex color — when `addonId` is also set, the current value is applied as a tint to that addon. |
| `options` | string[] | `[]` | Fixed list of allowed values. If empty, the Mirror GUI renders a free-text input (suitable for hex colors or arbitrary strings). If populated, it renders a cycle button. |
| `default` / `defaultValue` | string | `""` | Default value used when the player has not yet chosen one. Both key names are accepted. |
| `hidden` | boolean | `false` | If `true`, excluded from the Mirror GUI but still stored, available as a placeholder, and used in cosmetic resolution. Useful for computed or admin-set values. |
| `addonId` | string | null | A single fixed addon ID to always activate for this race's cosmetics. When `type` is `"tint"`, the current value is applied as a hex tint color to this addon. |
| `addons` / `addon_data` | object | null | Maps each option value to the addon(s) to activate. `addons` is the preferred key. See below. |

### The `addons` Mapping Object

Each key in `addons` corresponds to an option value (matching an entry in `options`). The value can be:

- **A string** — the addon ID to activate directly. Supports placeholders such as `{color}` or `{tail_count}`.
- **An array** — a list of entries (strings or objects) resolved in order. For object entries with a `condition`, resolution stops at the first passing entry; subsequent entries act as fallbacks.
- **An object** with:
  - `id` (string, required) — the addon ID to activate. Supports placeholders.
  - `tint` (string, optional) — a hex literal or `{key}` placeholder applied as a tint color to this addon.
  - `condition` (object, optional) — a standard [[Conditions]] block; this entry is skipped when the condition fails.

Additionally, the `addons` object may contain a special `"pattern"` key. Its value is a string where `{self}` is substituted with the current option value to form an addon ID. Useful when all options share a naming convention.

```json
{
  "creraces:customization": [
    {
      "id": "tail_count",
      "type": "property",
      "options": ["1", "2", "3", "4", "5", "6", "7", "8", "9"],
      "defaultValue": "1",
      "hidden": true
    },
    {
      "id": "tail_style",
      "type": "property",
      "options": ["standard", "alt"],
      "defaultValue": "standard",
      "addons": {
        "standard": "kitsune_tails_{tail_count}_{color}",
        "alt": [
          {
            "id": "kitsune_tails_{tail_count}_{color}_alt",
            "condition": {
              "type": "creraces:customization_equals",
              "id": "tail_count",
              "values": ["3", "4", "5"]
            }
          },
          "kitsune_tails_{tail_count}_{color}"
        ]
      }
    },
    {
      "id": "feather_color",
      "type": "tint",
      "addonId": "twilight_lib:harpy_wings",
      "defaultValue": "#FFFFFF"
    },
    {
      "id": "leg_style",
      "type": "property",
      "options": ["standard", "alt"],
      "defaultValue": "standard",
      "addons": {
        "standard": [
          { "id": "twilight_lib:harpy_thighs", "tint": "{feather_color}" },
          { "id": "twilight_lib:harpy_legs",   "tint": "{leg_color}" }
        ],
        "alt": [
          { "id": "twilight_lib:harpy_thighs_alt", "tint": "{feather_color}" },
          { "id": "twilight_lib:harpy_legs_alt",   "tint": "{leg_color}" }
        ]
      }
    }
  ]
}
```

### Mirror GUI Behavior

| Condition | Widget Rendered |
| :--- | :--- |
| `options` is empty | Free-text `EditBox` (any string, e.g. a hex color) |
| `options` is populated | `CycleButton` cycling through the listed values |
| `hidden: true` | Not rendered; value is accessible server-side only |

Translation keys used by the GUI:

- **Field label**: `cust.creraces.<id>`
- **Cycle button value**: `gui.creraces.mirror.<id>.<value>`

### Inheritance Behavior

When a child race inherits from a parent via `creraces:parent_race` or `creraces:parent_races`, the `creraces:customization` array is **merged by `id`**: a child entry whose `id` matches a parent entry fully replaces that parent entry. Entries with new IDs are appended. This differs from trait category arrays, which always append.

