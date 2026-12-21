# Abilities

Abilities are JSON files in `data/creraces/abilities/`.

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
| `creraces:race` | String / List | Restricts this ability to specific race IDs. When learning from a scroll, a parent race also admits its sub-races, `creraces:spirit` / `creraces:mini` / `creraces:large` match any race with `creraces:is_spirit` / `creraces:is_mini` / `creraces:is_large`, and `creraces:aquatic` / `creraces:undead` also match races with the matching `is_*` flag. |
| `creraces:condition` | [[Conditions]] | The ability only fires while this is `true`. Ignored by `INNATE`. |
| `creraces:condition_fail_message` | String | Translation key shown on the actionbar when `creraces:condition` returns `false`. Falls back to `msg.creraces.condition_failed` if omitted. |
| `creraces:actions` | List | [[Actions]] executed on activation. |
| `creraces:copied_by_clones` | Boolean | Whether clones that copy abilities (`summon_clones` in [[Actions]]) repeat this one. Default: `true`. |
| `creraces:on_deactivate` | List | [[Actions]] executed when the ability is unequipped, its active time runs out, or a passive's condition stops holding. |
| `creraces:wiki_page` | String | Wiki page slug for the in-game documentation browser. |
| `creraces:remote_description` | Object | CSS selector config for fetching the short tooltip from the wiki. |
| `creraces:remote_full_description` | Object | CSS selector config for fetching the full in-game wiki view. |

---

## Ability Reference
For a step-by-step guide on creating custom skills, see the **[[Creating-Your-First-Ability]]** tutorial.

### Core Types
- **`ACTIVE`**: Manual trigger with cost and cooldown.
- **`PASSIVE`**: While equipped in any slot and `creraces:condition` holds, its `creraces:actions` re-run every `PASSIVE_EXECUTION_INTERVAL` ticks (default `20`).
- **`INNATE`**: Like `PASSIVE`, but always on.
- **`ULTIMATE`**: Same as `ACTIVE`.

### HUD Borders

| Type | Border |
| :--- | :--- |
| `INNATE` | Gray. |
| `PASSIVE` | Green while `creraces:condition` holds, otherwise gray. |
| `ACTIVE` / `ULTIMATE` | Red when the player can't afford it, green while its state is above `0`, otherwise none. |

### Cooldown & Haste
The `creraces:ability_haste` attribute reduces base cooldown speeds:
- **Calculation**: `Effective Cooldown = Base Cooldown * (1.0 - (Haste / 100))`
- **Standard Cap**: 40% reduction (unless configured otherwise via `ABILITY_HASTE_CAP`).

### Ability Slots

`ACTIVE` abilities must be in one of the five slots, `A1` to `A5`, to be used.

On race selection, `creraces:starting_abilities` fill `A1` and `A2`, then each of `A3`-`A5` the player has a key bound for, in order.

### HUD Overlay Bars

An ability (or race, or item power) lists its HUD bars in `creraces:overlay_bars`. A race's bars are shown while it is the player's race (child races add to their parents' bars); an ability's while it is available to the race; an item power's while something the player wears or holds gives it.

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

---

## Unlocking Abilities via the Research Table

Abilities can be granted to players through the **Research Table** by matching an essence pattern defined in a [[Research]]. The recipe file must live at `data/<namespace>/research_recipes/<name>.json` and reference this ability's ID.
