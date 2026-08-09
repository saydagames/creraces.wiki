# Creating Your First Race

This guide walks you through the process of defining a custom race in CreRaces. All races are defined as JSON files located in `data/creraces/races/`.

---

## 1. Minimal Configuration
A basic race requires at least a name and that's technically it if you want nothing from it.

```json
{
  "creraces:name": "race.creraces.human.name"
}
```

---

## 2. Core Stats & Scaling
Fine-tune the baseline power and physical scale of your race.

- `creraces:scale`: (Object) Adjusts the physical size of the player using specific sub-scales (e.g., `{"base": 2.0}`).
- `creraces:base_ap` / `base_ad` / `base_ah` / `base_cr`: Baseline engine stats (Ability Power, Attack Damage, Haste, Crit).
- `creraces:resource_type`: Defines the energy system used. Available types: `MANA`, `ENERGY`, `GRIT`, `RAGE`, `SOUL`, `STACKS`, or `NONE`.

### Inheritance & Social
- `creraces:parent_race`: (String) Inherits all fields/mechanics from another race ID. Ideal for single inheritance sub-races.
- `creraces:parent_races`: (Array) List of race IDs to inherit from. Parents are resolved in order (first parents have higher priority).
- `creraces:gstate`: Forced gender state: `"MALE"`, `"FEMALE"`, or `"BOTH"`.
- `creraces:state`: (Enum) Development status: `"FINISHED"`, `"NEW"`, `"UNFINISHED"`, or `"EXPERIMENTAL"`. This determines the UI overlay icon in selection screens. Leave empty for state `"FINISHED"` by default.

### Advanced Behaviors
- **Passive flags** such as `creraces:burns_in_sunlight`, `creraces:can_breathe_underwater`, and `creraces:no_hunger` are defined at the **root level** of the race JSON — there is no wrapper key. See the full catalog in the **[[Passives]]** documentation.
- **Special Identity Flags**: Fields like `creraces:is_spirit`, `creraces:is_tiny`, `creraces:is_aquatic`, and `creraces:is_undead` determine core physical behaviors. See the **[[Races#special-identity-flags]]** reference.

---

## 3. UI & Personalization
Customize how the race appears in the selection screens.

### Dimensions
Fine-tune the placement of splash art and name textures:
- `creraces:splash_x/y/w/h`: Position and size of the featured splash art.
- `creraces:name_tex_x/y/w/h`: Position and size of the name texture boxes.

### Discovery
Link your race to this wiki or other external resources:
- `creraces:wiki_page`: The wiki slug (URL segment) for the in-game documentation browser.
- `creraces:remote_description`: CSS selector used to scrape the description from the wiki page.
- `creraces:remote_passive`: Configuration for scraping passive ability documentation.

---

## 4. Starting Configuration
Define what a player receives upon choosing this race:
- `creraces:starting_abilities`: A list of ability IDs granted immediately.
- `creraces:starting_items`: A list of item IDs granted immediately.
- `creraces:customization`: Definitions for the Mirror GUI (hair styles, colors, etc.). See [[Customization]].

---

## Example: Kitsune Pattern
The Kitsune is a classic example of a resource-heavy race with custom traits.

```json
{
  "creraces:name": "race.creraces.kitsune.name",
  "creraces:resource_type": "MANA",
  "creraces:base_ap": 10,
  "kitsune_traits": [
    { 
      "id": "kitsune_mana",
      "type": "creraces:attribute_modifier",
      "attribute": "creraces:max_mana",
      "value": { "base": 150.0 }, 
      "operation": "addition"
    },
    { 
      "id": "kitsune_health",
      "type": "creraces:attribute_modifier",
      "attribute": "minecraft:generic.max_health",
      "value": { "base": 20.0 },
      "operation": "addition"
    }
  ],
  "creraces:starting_abilities": ["creraces:foxfire"]
}
```

> [!TIP]
> Use the [[Traits]] documentation to explore more components you can add to your race.

---

## 5. Appearance Textures

Set the actual texture assets displayed in the selection and race-browser screens. All values are ResourceLocations in `namespace:path` form.

- `creraces:icon`: (String) Small icon shown in compact race lists. Default: `minecraft:textures/item/barrier.png`.
- `creraces:portrait`: (String) Full portrait rendered in the race detail panel. Default: `creraces:textures/screens/race.png`.
- `creraces:splash`: (String) Large splash art displayed behind the race card. Default: `creraces:textures/screens/unknown_splash.png`.
- `creraces:name_texture`: (String, optional) Stylized name image overlay rendered over the race title. Omit to fall back to the built-in text renderer.
- `creraces:bg_texture`: (String) Background texture for the selection screen while this race is highlighted. Default: `creraces:textures/screens/selection_bg.png`.

---

## 6. Ordering, Metadata & Visibility

- `creraces:description`: (String) Translation key for a long-form lore description shown in the race browser.
- `creraces:index`: (Number) Sort position in the race selection screen; lower values appear first. Default: `MAX_VALUE` (appended last).
- `creraces:difficulty`: (Integer) UI difficulty rating displayed on the selection card. Default: `0`.
- `creraces:selectable`: (Boolean) Whether this race appears in the player selection screen. Set to `false` for template or programmatically-assigned races that should not be player-choosable. Default: `true`.

---

## 7. Spawn & Respawn Behavior

Teleport a player to a specific location when they choose this race, or define a custom default respawn point used when no bed or respawn anchor is active.

- `creraces:selection_dimension`: (String, optional) Dimension ResourceLocation (`namespace:path`) to teleport the player to upon race selection.
- `creraces:selection_pos`: (Object `{"x": …, "y": …, "z": …}`, optional) World coordinates to teleport to on race selection. Pair with `creraces:selection_dimension`.
- `creraces:respawn_dimension`: (String, optional) Dimension used as the default respawn point when no bed or anchor is set. Falls back to world spawn when omitted.
- `creraces:respawn_pos`: (Object `{"x": …, "y": …, "z": …}`, optional) Fixed default respawn coordinates. Only applied when present.

---

## 8. Explicit Trait Array

In addition to the free-form category-array syntax used in the Kitsune example (`"kitsune_traits": [...]`), traits can be declared under the reserved key `creraces:traits`. Both forms are collected and merged — category arrays are processed first, then `creraces:traits` entries are appended.

```json
{
  "creraces:name": "race.creraces.example.name",
  "creraces:traits": [
    {
      "id": "example_health",
      "type": "creraces:attribute_modifier",
      "attribute": "minecraft:generic.max_health",
      "value": { "base": 10.0 },
      "operation": "addition"
    }
  ]
}
```

> [!NOTE]
> Use `creraces:traits` when you want traits to be clearly separated from custom category groups, or when writing a race that has no category-specific grouping at all.
