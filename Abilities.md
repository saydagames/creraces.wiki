# Abilities

Abilities are active or passive player-triggered skills that define a race's unique gameplay loop. They are defined via JSON files in `data/creraces/abilities/`.

> [!NOTE]
> Abilities follow the global [[Engine Formatting Standards|Home]].

---

## Field Reference

| Field | Type | Description |
| :--- | :--- | :--- |
| `creraces:name` | String | (Translatable) Display name shown in the GUI. |
| `creraces:description` | String | (Translatable) Flavor/technical text shown in tooltips. |
| `creraces:type` | Enum | Activation style: `ACTIVE`, `PASSIVE`, `INNATE`, or `ULTIMATE`. Default: `ACTIVE`; an unknown value logs a warning and falls back to `ACTIVE`. |
| `creraces:icon` | ResourceLocation | Item ID rendered as the item (e.g. `minecraft:feather`), or a texture path containing `textures/` or ending in `.png` (e.g. `creraces:textures/icons/leaf.png`). Default: the barrier texture. |
| `creraces:cooldown` | Integer | Base cooldown in ticks before the ability can be used again. Default: `0`. |
| `creraces:cost` | Integer | Resource amount consumed on activation. Default: `0`. |
| `creraces:persistent` | Boolean | Toggle state survives player death. Default: `false`. |
| `creraces:race` | String / List | Restricts this ability to specific race IDs. When learning from a scroll, a parent race also admits its sub-races, `creraces:spirit` / `creraces:tiny` match any race with `creraces:is_spirit` / `creraces:is_tiny`, and `creraces:aquatic` / `creraces:undead` also match races with the matching `is_*` flag. |
| `creraces:condition` | [[Conditions]] | Logic gate — ability will not fire if this returns `false`. |
| `creraces:condition_fail_message` | String | Translation key shown on the actionbar when `creraces:condition` returns `false`. Falls back to `msg.creraces.condition_failed` if omitted. |
| `creraces:actions` | List | [[Actions]] executed on activation. |
| `creraces:copied_by_clones` | Boolean | Whether [[Clones]] that copy abilities repeat this one. Default: `true`. |
| `creraces:on_deactivate` | List | [[Actions]] executed when the ability is unequipped or its active time runs out. |
| `creraces:wiki_page` | String | Wiki page slug for the in-game documentation browser. |
| `creraces:remote_description` | Object | CSS selector config for fetching the short tooltip from the wiki. |
| `creraces:remote_full_description` | Object | CSS selector config for fetching the full in-game wiki view. |

---

## Ability Reference
For a step-by-step guide on creating custom skills, see the **[[Creating-Your-First-Ability]]** tutorial.

### Core Types
- **`ACTIVE`**: Manual trigger with cost and cooldown.
- **`PASSIVE`**: While equipped in any slot, its `creraces:actions` re-run every `PASSIVE_EXECUTION_INTERVAL` ticks (default `20`); `creraces:on_deactivate` undoes them when it is unequipped. Suited to lasting bonuses such as an `attribute_modifier`.
- **`INNATE`**: Runs the same way as `PASSIVE`.
- **`ULTIMATE`**: Parses without a warning, but nothing in the engine treats it differently from `ACTIVE`.

### Cooldown & Haste
The `creraces:ability_haste` attribute reduces base cooldown speeds:
- **Calculation**: `Effective Cooldown = Base Cooldown * (1.0 - (Haste / 100))`
- **Standard Cap**: 40% reduction (unless configured otherwise via `ABILITY_HASTE_CAP`).

### Ability Slots

`ACTIVE` abilities must be equipped into a named slot before they can be triggered by their keybind. Five slots are available:

| Slot | Color |
| :--- | :--- |
| `A1` | Green |
| `A2` | Red |
| `A3` | Yellow |
| `A4` | Blue |
| `A5` | Orange |

On race selection, the first two abilities listed in `creraces:starting_abilities` (defined in the race JSON) are automatically placed into `A1` and `A2`. Players can re-slot abilities at any time from the Ability Management screen.

### HUD Overlay Bars

An ability (or race) lists its HUD bars in `creraces:overlay_bars`. A race's bars are shown while it is the player's race (child races add to their parents' bars); an ability's while it is available to the race.

```json
"creraces:overlay_bars": [
    { "source": "state:creraces:stacks", "max": 1000, "color": "#FF4500", "name": "Fury Stacks" },
    { "source": "cooldown:creraces:flight_exhaustion", "max": 400, "name": "Flight Exhaustion" }
]
```

| Property | Type | Description |
| :--- | :--- | :--- |
| `source` | String | `state:<id>`, `cooldown:<id>` or `resource:<name>` (see [[Scaling]]). |
| `max` | Integer | The value of a full bar. Default: `100`. |
| `color` | String | `"#RRGGBB"` or `"#AARRGGBB"`. Default: grey. |
| `name` | String | Text shown next to the bar; may be a translation key. Defaults to the source's ID. |

A bar is hidden while its value is `0`.

### Integration
Abilities support [[Actions]], [[Conditions]], and [[Creating-Your-First-Ability]] (Remote Documentation section) for extensive customization.

---

## Unlocking Abilities via the Research Table

Abilities can be granted to players through the **Research Table** by matching an essence pattern defined in a [[Research]]. The recipe file must live at `data/<namespace>/research_recipes/<name>.json` and reference this ability's ID.

---

Explore the full catalog of [[Actions]] and [[Conditions]].
