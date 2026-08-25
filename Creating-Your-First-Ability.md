# Creating Your First Ability

Abilities are the core of a race's power, defining active and passive skills that players can trigger. All abilities are defined as JSON files in `data/creraces/abilities/`.

---

## 1. Metadata Reference

Every ability requires basic identification and configuration:

| Field | Type | Description |
| :--- | :--- | :--- |
| `creraces:name` | String | (Translatable) The display name in the GUI. |
| `creraces:description` | String | (Translatable) Flavor and technical details. |
| `creraces:type` | Enum | Activation style: `ACTIVE`, `PASSIVE`, `INNATE`, or `ULTIMATE`. |
| `creraces:icon` | ResourceLocation | Texture ID (e.g., `minecraft:textures/item/diamond.png`). |
| `creraces:cooldown` | Integer | Base time in ticks (20 ticks = 1 second) before reuse. |
| `creraces:cost` | Integer | Resource amount consumed on activation. |
| `creraces:persistent` | Boolean | Whether toggle states persist across deaths. |
| `creraces:race` | List/ID | (Optional) Limit this ability to specific [[Races]]. |
| `creraces:condition` | [[Conditions]] | (Optional) Logic check that must pass to trigger. |

---

## 2. Activation Types

- **`ACTIVE`**: Manually triggered via the skill wheel or a keybind.
- **`PASSIVE`**: Always active when enabled; can be toggled via the GUI.
- **`INNATE`**: Permanent race traits that cannot be disabled by the player.
- **`ULTIMATE`**: High-power active abilities that typically have long cooldowns.

---

## 3. Logic Hooks (Actions)

The `creraces:actions` list is where you define what actually happens when the ability is triggered.

- **`creraces:actions`**: Executed on activation. 
- **`creraces:on_deactivate`**: Executed when a `PASSIVE` or persistent ability is turned off.

### Execution Logic
- **Fail-Safe**: If any action returns `false` (e.g., a raycast misses a target), subsequent actions are skipped, and **no cost or cooldown is applied**. This ensures players aren't punished for missed skillshots.
- **Auto-Raycast**: Block-based actions inside these lists automatically receive a `lookTarget` position based on the player's crosshair (5-block range).

---

## Example: Kitsune Foxfire
This active ability toggles a Foxfire state. On activation it jumps the player upward, emits soul fire particles, and plays a fox sound. Deactivation plays a lower-pitched sound. No cooldown or cost — it's a free toggle.

```json
{
  "creraces:name": "ability.creraces.foxfire.name",
  "creraces:description": "ability.creraces.foxfire.description",
  "creraces:type": "ACTIVE",
  "creraces:icon": "minecraft:textures/item/blaze_powder.png",
  "creraces:cooldown": 0,
  "creraces:cost": 0,
  "creraces:persistent": false,
  "creraces:race": ["creraces:kitsune"],
  "creraces:actions": [
    {
      "type": "creraces:toggle_state",
      "state": "foxfire",
      "on_value": 2,
      "off_value": 0,
      "on_enable": [
        {
          "type": "creraces:play_sound",
          "sound": "minecraft:entity.fox.ambient",
          "volume": 1.0,
          "pitch": 1.2
        },
        {
          "type": "creraces:spawn_particles",
          "particle": "minecraft:soul_fire_flame",
          "count": 20,
          "speed": 0.1,
          "dx": 0.5,
          "dy": 0.5,
          "dz": 0.5
        },
        {
          "type": "creraces:dash",
          "power": { "base": 0.4 },
          "direction": "up"
        }
      ],
      "on_disable": [
        {
          "type": "creraces:play_sound",
          "sound": "minecraft:entity.fox.ambient",
          "volume": 1.0,
          "pitch": 0.8
        }
      ]
    }
  ],
  "creraces:wiki_page": "Ability:Foxfire"
}
```

### Per-Action: `chance`

Any action object may include an optional `chance` field. When present, the engine rolls a random number each execution; if the roll fails the action is skipped and treated as successful (the chain continues and no cost or cooldown is withheld).

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `chance` | [[Scaling\|ScalingValue]] | `1.0` | Probability (0.0–1.0) the action fires. `0.5` fires roughly half the time. |

```json
{
  "type": "creraces:apply_effect",
  "effect": "minecraft:poison",
  "duration": 60,
  "chance": 0.5
}
```

### Overlay Bars

Any action can render an extra resource bar on the player's HUD by including `"show_bar": true` in its JSON object. The engine scans the entire action hierarchy automatically — no top-level ability field is required. Three action types support this feature:

| Action Type | Required Extra Fields | Bar Source |
| :--- | :--- | :--- |
| `creraces:set_cooldown` | _(none beyond the normal `id` and `value`)_ | Tracks the cooldown stored under `id`; the `value` field becomes the bar maximum. |
| `creraces:modify_resource` / `creraces:modify_value` | `bar_max` (Integer) | Tracks the resource or state stored under `resource`; `bar_max` becomes the bar maximum. |
| `creraces:flight` (trait, see [[Traits]]) | _(none beyond the normal `exhaustion_cooldown` and `exhaustion_duration`)_ | Tracks the exhaustion cooldown; `exhaustion_duration` becomes the bar maximum. |

Optional companion fields (valid on all three):

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `bar_color` | String or Integer | `0xFFAAAAAA` | ARGB color as a hex string (`"#RRGGBB"` or `"0xAARRGGBB"`) or a raw integer. |
| `label` | String | ID path | Text displayed next to the bar in the HUD. Deliberately not `name` — on trait objects like `creraces:flight`, `name` is already reserved for the trait's own stable ID. |

```json
{
  "type": "creraces:set_cooldown",
  "id": "creraces:my_charge",
  "value": 200,
  "show_bar": true,
  "bar_color": "#FF6600",
  "label": "Charge"
}
```

---

## 4. Cooldowns & Haste
The `creraces:ability_haste` attribute dynamically reduces your base cooldowns.

- **Formula**: `Effective Cooldown = Base Cooldown * (1.0 - (Haste / 100))`
- **Standard Cap**: By default, haste is capped at `40.0` (40% reduction) to prevent infinite spam, though this can be changed in server configs.

---

## 5. Advanced: Remote Documentation
You can connect in-game tooltips directly to this wiki:
- `creraces:wiki_page`: URL to the full wiki page.
- `creraces:remote_description`: CSS selector for the short tooltip snippet.
- `creraces:remote_full_description`: CSS selector for the expansive in-game wiki view.

> [!TIP]
> Explore the list of available [[Actions]] and [[Conditions]] to build complex logic for your abilities.
