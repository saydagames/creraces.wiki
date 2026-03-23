# Abilities

Abilities are active or passive player-triggered skills that define a race's unique gameplay loop. They are defined via JSON files in `data/creraces/abilities/`.

> [!NOTE]
> Abilities follow the global [[Engine Formatting Standards|Home]].

---

## Metadata Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `creraces:name` | String | (Translatable) The display name of the ability. |
| `creraces:description` | String | (Translatable) Technical and flavor description. |
| `creraces:type` | Enum | The activation style (`ACTIVE`, `PASSIVE`, `INNATE`, `ULTIMATE`). |
| `creraces:icon` | ResourceLocation | Texture ID (e.g., `minecraft:textures/item/diamond.png`). |
| `creraces:cooldown` | Integer | Base time in ticks before the ability can be reused. |
| `creraces:cost` | Integer | Resource amount consumed on successful activation. |
| `creraces:persistent` | Boolean | If `true`, toggle states persist across deaths/restarts. |
| `creraces:race` | List/ID | Restricted to specific [[Races]] (optional). |
| `creraces:condition` | [[Condition|Conditions]] | A logic check that must pass to trigger the ability. |

---

## Ability Types

- **`ACTIVE`**: Triggered manually via keybind. Requires cost/cooldown.
- **`PASSIVE`**: Automatically active but can be toggled via GUI (persistent).
- **`INNATE`**: Permanent race traits that cannot be disabled.
- **`ULTIMATE`**: Powerful active abilities with unique global cooldowns.

---

## Logic Hooks

### 1. `creraces:actions`
A list of [[Actions]] executed when the ability is **activated**. 
*   **Fail-Safe**: If any action returns `false` (e.g., a raycast misses a target), subsequent actions are skipped, and **no cost or cooldown is applied**.
*   **Auto-Raycast**: Block-based actions inside this list automatically receive a `lookTarget` position based on the player's crosshair (5-block range).

### 2. `creraces:on_deactivate`
A list of [[Actions]] executed when a `PASSIVE` or persistent `ACTIVE` ability is turned off.

---

## Ability Haste
The `creraces:ability_haste` attribute dynamically reduces cooldowns using the following logic:
- **Formula**: `Effective Cooldown = Base Cooldown * (1.0 - (Haste / 100))`
- **Cap**: Default haste is capped at `40.0` (40% reduction) unless overridden in server config.

---

## Example Ability
```json
{
  "creraces:name": "ability.creraces.foxfire.name",
  "creraces:description": "ability.creraces.foxfire.description",
  "creraces:type": "ACTIVE",
  "creraces:icon": "twilight:textures/items/fox_fire.png",
  "creraces:cooldown": 100,
  "creraces:cost": 10,
  "creraces:race": "creraces:kitsune",
  "creraces:condition": {
    "type": "creraces:in_sunlight",
    "value": false
  },
  "creraces:actions": [
    {
      "type": "creraces:spawn_projectile",
      "projectile": "twilight:foxfire"
    }
  ]
}
```

---

## Remote Documentation
Abilities support dynamic documentation fetchers:
- `creraces:wiki_page`: URL to the full GitHub Wiki page.
- `creraces:remote_description`: Object defining the selector for short UI tooltips.
- `creraces:remote_full_description`: Object defining the selector for the in-game wiki screen.
