# Abilities

Abilities are active or passive player-triggered skills that define a race's unique gameplay loop. They are defined via JSON files in `data/creraces/abilities/`.

> [!NOTE]
> Abilities follow the global [[Engine Formatting Standards|Home]].

---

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

### Integration
Abilities support [[Actions]], [[Conditions]], and [Remote Documentation](Creating-Your-First-Ability#5-advanced-remote-documentation) for extensive customization.

---

Explore the full catalog of [[Actions]] and [[Conditions]].
