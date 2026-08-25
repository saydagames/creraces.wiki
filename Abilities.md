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
| `creraces:type` | Enum | Activation style: `ACTIVE`, `PASSIVE`, `INNATE`, or `ULTIMATE`. |
| `creraces:icon` | ResourceLocation | Texture path (e.g., `minecraft:textures/item/diamond.png`). |
| `creraces:cooldown` | Integer | Base cooldown in ticks before the ability can be used again. |
| `creraces:cost` | Integer | Resource amount consumed on activation. |
| `creraces:persistent` | Boolean | Toggle state survives player death. Default: `false`. |
| `creraces:race` | String / List | Restricts this ability to specific race IDs. |
| `creraces:condition` | [[Conditions]] | Logic gate — ability will not fire if this returns `false`. |
| `creraces:condition_fail_message` | String | Translation key shown on the actionbar when `creraces:condition` returns `false`. Falls back to `msg.creraces.condition_failed` if omitted. |
| `creraces:actions` | List | [[Actions]] executed on activation. |
| `creraces:on_deactivate` | List | [[Actions]] executed when a `PASSIVE`/persistent ability is turned off. |
| `creraces:wiki_page` | String | Wiki page slug for the in-game documentation browser. |
| `creraces:remote_description` | Object | CSS selector config for fetching the short tooltip from the wiki. |
| `creraces:remote_full_description` | Object | CSS selector config for fetching the full in-game wiki view. |

---

## Ability Reference
For a step-by-step guide on creating custom skills, see the **[[Creating-Your-First-Ability]]** tutorial.

### Core Types
- **`ACTIVE`**: Manual trigger with cost and cooldown.
- **`PASSIVE`**: Togglable permanent effects.
- **`INNATE`**: Unconditional racial trait, always active.
- **`ULTIMATE`**: High-impact skills with global cooldowns.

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

Individual action objects inside `creraces:actions` can project a progress bar onto the HUD overlay by adding `"show_bar": true` to the action. No top-level field is required — the engine collects bars by scanning the actions list.

Supported source actions:
- `creraces:set_cooldown` — tracks the named cooldown by `id`.
- `creraces:modify_value` — tracks a named persistent state by `resource`.
- `creraces:flight` (trait) — tracks the `exhaustion_cooldown` set on resource depletion. See [[Traits]].

Inline properties on the action object:

| Property | Type | Description |
| :--- | :--- | :--- |
| `show_bar` | Boolean | Enables the HUD overlay bar for this action. |
| `bar_color` | String / Integer | Hex color (`"#RRGGBB"` or `"0xAARRGGBB"`) or integer ARGB. Default: `0xFFAAAAAA`. |
| `bar_max` | Integer | Maximum value for the bar. Required when `show_bar` is `true` on `modify_resource`/`modify_value`. |
| `label` | String | Text shown on the bar. Defaults to the cooldown/resource key path. Not `name` — that field is reserved on trait objects (e.g. `creraces:flight`) for the trait's own stable ID. |

### Integration
Abilities support [[Actions]], [[Conditions]], and [[Creating-Your-First-Ability]] (Remote Documentation section) for extensive customization.

---

## Unlocking Abilities via the Research Table

Abilities can be granted to players through the **Research Table** by matching an essence pattern defined in a [[Research]]. The recipe file must live at `data/<namespace>/research_recipes/<name>.json` and reference this ability's ID.

---

Explore the full catalog of [[Actions]] and [[Conditions]].
