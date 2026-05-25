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
