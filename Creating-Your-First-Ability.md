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
- **`ULTIMATE`**: High-power active abilities that typically have long global cooldowns.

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
This active ability spawns a projectile if the player is not in direct sunlight.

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
