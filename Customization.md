# Customization & Integration

Customizations are per-player values, set in the Mirror GUI or by actions, and read by placeholders, [[Scaling]] and [[Conditions]].

> [!NOTE]
> All customization root keys in a Race JSON (like `creraces:customization` and `creraces:race_defaults`) MUST be prefixed as per the [[Engine Formatting Standards|Home]].

---

## Placeholders

`{key}` in a string is replaced with the player's value.

### Universal Syntax
Wrap any customization key in curly braces: `{key}`.

| Placeholder | Resolution | Source |
| :--- | :--- | :--- |
| `{race}` | `creraces:human`, etc. | Player's current Race ID |
| `{gstate}` | `0` or `1` | The appearance the player shows (0=Masculine, 1=Feminine): their pick, or on Automatic their race's, or their preference where the race allows both |
| `{gender}` | `male` or `female` | The same, as a word |
| `{any_key}` | `blue`, `1.5`, etc. | Value stored in the customization map |

### Example: Dynamic Morph
Morph into an entity variant based on the player's chosen color:
```json
{
  "type": "creraces:morph",
  "entity_type": "twilight_lib:{color}_fox",
  "tint": "{fur_tint}"
}
```
If the player's `color` customization is `silver`, the engine resolves this to `twilight_lib:silver_fox`, tinted with their `fur_tint`.

### Tints in the Mirror
A `"type": "tint"` customization gets a hex field and a colour picker in the Mirror. Races on the `mirror_locked_color_races` config list, and their sub-races, can't change tints there. The list holds `creraces:fairy` by default.

---

## Integration with Logic

The `custom:` prefix allows scaling and conditions to interact with persistent player data.

### 1. Scaling Logic
Reference a custom numeric value in any [[Scaling]] block:
```json
"amount": {
  "base": 0.0,
  "scales_with": "custom:stored_energy",
  "factor": 1.0
}
```
> [!TIP]
> For plain numbers such as stacks or counters, use `state:` instead. See [[Scaling]].

> [!TIP]

### 2. Condition Logic
Check the current value of a customization key using `creraces:customization` (an unset key reads as the race's default; without `values` it checks the key is set). Use `creraces:race` for the race, and `creraces:compare` on `resource:gstate` for the gender state.
```json
{
  "type": "creraces:customization",
  "customization": "tail_count",
  "values": ["3", "4", "5"]
}
```

---

## Modifying Data

Use the `creraces:set_customization` action to save data mid-game.

### Action Parameters
- `key`: The customization ID to save to.
- `value`: A [[Data-Values]] value, stored as text: a literal (`"blue"`), a [[Scaling]] value (`{ "type": "double", "scaling": "position(self, x)" }` for a coordinate), or something read off an entity.
- `operation`: `set` or `remove` (deletes the key). Default: `set`.

For numbers you only calculate with, `modify_value` with `custom:<key>` is simpler.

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
| `default` | String | `""` | Value used before the player has customized this option. |
| `hidden` | Boolean | `false` | If `true`, the option is invisible in the Mirror GUI but still readable by placeholders and logic. Only the server can change it, through `set_customization`. |
| `addon` | String | `null` | A single Twilight Lib addon ID that is always activated when this customization is applied. If `type` is `tint`, the current value tints this addon. |
| `addons` | Object | `null` | Maps option values to addon IDs. See below. |

### Option Types

| Type | Behavior |
| :--- | :--- |
| `property` | General-purpose string value. No automatic cosmetic side-effect. |
| `tint` | Treats the value as a hex color (`#RRGGBB`) and tints the addon referenced by `addon` with it. |

### Example: Cycle Cosmetic Option

```json
{
  "creraces:customization": [
    {
      "id": "tail_style",
      "type": "property",
      "options": ["fluffy", "thin", "none"],
      "default": "fluffy",
      "addons": {
        "fluffy": "twilight_lib:fluffy_tail",
        "thin":   "twilight_lib:thin_tail"
      }
    }
  ]
}
```
When the player selects `thin`, the engine activates `twilight_lib:thin_tail`. The `"none"` option has no entry in `addons`, so no addon is activated.

### Example: Tint Option

```json
{
  "id": "fur_color",
  "type": "tint",
  "default": "#CC8844",
  "addon": "twilight_lib:wolf_fur"
}
```
The addon `twilight_lib:wolf_fur` is always activated, and the hex value stored in `fur_color` is applied as its color tint.

### The `addons` Object

Each key in `addons` corresponds to an option value. Its value can be:

- **A string** — the addon ID to activate directly. Supports placeholders such as `{color}` or `{tail_count}`.
- **An array** — a fallback chain. Entries resolve in order; the first to succeed stops evaluation. A string or a conditionless object always succeeds. An object with a `condition` succeeds only when the condition passes; otherwise evaluation continues to the next entry.
- **An object** with:
  - `addon` (string, required) — the addon ID to activate. Supports placeholders.
  - `tint` (string, optional) — a hex literal or `{customization}` placeholder that tints this addon.
  - `condition` (object, optional) — a standard [[Conditions]] block; this entry is skipped when the condition fails.

Additionally, the object may contain a special `"pattern"` key whose value is a string where `{self}` is substituted with the current option value to form an addon ID:

```json
"addons": {
  "pattern": "twilight_lib:{self}_wings"
}
```
If the player's choice is `angel`, this resolves to `twilight_lib:angel_wings`.

### Example: Complex Multi-Entry Customization

```json
{
  "creraces:customization": [
    {
      "id": "tail_count",
      "type": "property",
      "options": ["1", "2", "3", "4", "5", "6", "7", "8", "9"],
      "default": "1",
      "hidden": true
    },
    {
      "id": "tail_style",
      "type": "property",
      "options": ["standard", "alt"],
      "default": "standard",
      "addons": {
        "standard": "kitsune_tails_{tail_count}",
        "alt": [
          {
            "addon": "kitsune_tails_{tail_count}_alt",
            "condition": {
              "type": "creraces:customization",
              "customization": "tail_count",
              "values": ["3", "4", "5"]
            }
          },
          "kitsune_tails_{tail_count}"
        ]
      }
    },
    {
      "id": "feather_color",
      "type": "tint",
      "addon": "twilight_lib:harpy_wings",
      "default": "#FFFFFF"
    },
    {
      "id": "leg_style",
      "type": "property",
      "options": ["standard", "alt"],
      "default": "standard",
      "addons": {
        "standard": { "addon": "twilight_lib:harpy_legs", "tint": "{feather_color}" },
        "alt":      { "addon": "twilight_lib:harpy_legs_alt", "tint": "{feather_color}" }
      }
    }
  ]
}
```

### Translation Keys

- **Field label**: `cust.creraces.<id>`
- **Cycle button value**: `gui.creraces.mirror.<id>.<value>`

### Inheritance Behavior

A child entry whose `id` matches a parent entry replaces it. Entries with new IDs are appended.

---
*For logic filters using these values, see [[Conditions]].*
