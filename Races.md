# Races

Races are defined via JSON files in `data/creraces/races/`.

> [!NOTE]
> Races follow the global [[Home#-engine-formatting-standards|Engine Formatting Standards]].

---

## 1. Prefixed Metadata & Identity

### Identity & Branding
- `creraces:name`: (Translatable) Display name.
- `creraces:description`: (Translatable) Flavor text.
- `creraces:icon`: Texture path (e.g., `minecraft:textures/item/diamond.png`).
- `creraces:portrait`: Background portrait for the selection screen.
- `creraces:splash`: Featured splash art.
- `creraces:bg_texture`: Background texture for the GUI.
- `creraces:name_texture`: Optional texture for the race title.

### Logic & Inheritance
- `creraces:parent_race`: Inherits all fields/mechanics from another race ID. Must be fully namespaced.
- `creraces:index`: (Double) Sorting index for the selection menu.
- `creraces:difficulty`: Star rating (1-5).
- `creraces:gstate`: `"MALE"`, `"FEMALE"`, or `"BOTH"`.

### Special Identity Flags
- `creraces:is_spirit`: (Boolean) Enables Spirit Realm mechanics.
- `creraces:is_tiny`: (Boolean) Adjusts hitbox/camera for small races.
- `creraces:stacks_affect_resource`: (Boolean) Stacks system influence.

---

## 2. Core Stats & Scaling
These define the baseline power and resource systems.

- `creraces:scale`: (Object/Double) See [[Scaling]].
- `creraces:base_ap` / `base_ad` / `base_ah` / `base_cr`: Core Stats.
- `creraces:resource_type`: `MANA`, `ENERGY`, `GRIT`, `RAGE`, `SOUL`, `STACKS`, `NONE`.
- `creraces:max_resource`: Capacity.

---

## 3. UI Customization (Dimensions)
Fine-tune where splash art and name textures appear in the selection screen.

- `creraces:splash_x/y/w/h`: Position and size of the splash art.
- `creraces:name_tex_x/y/w/h`: Position and size of the name texture boxes.

---

## 4. Discovery & Documentation
Connects the in-game GUI to external resources.

- `creraces:wiki_page`: Wiki slug for the documentation browser.
- `creraces:remote_description`: Selector for external descriptions.
- `creraces:remote_passive`: Configuration for external passive docs.

---

## 5. Starting Configuration
- `creraces:starting_abilities`: (List) IDs of abilities granted upon selection.
- `creraces:starting_items`: (List) IDs of items granted upon selection.
- `creraces:customization`: (List) Definitions for the Mirror GUI.

---

## 🎨 Example: Kitsune Pattern
Note how engine configuration is prefixed, while trait arrays use arbitrary custom names.

```json
{
  "creraces:name": "race.creraces.kitsune.name",
  "creraces:resource_type": "MANA",
  "creraces:can_fly": false,
  "kitsune_attributes": [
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

View the available trait components in the [[Traits]] documentation.

---

## 3. UI Customization (Dimensions)
Fine-tune where splash art and name textures appear in the selection screen.

- `creraces:splash_x/y/w/h`: Position and size of the splash art.
- `creraces:name_tex_x/y/w/h`: Position and size of the name texture boxes.

---

## 4. Discovery & Documentation
Connects the in-game GUI to external resources.

- `creraces:wiki_page`: Wiki slug for the documentation browser.
- `creraces:remote_description`: Selector for external descriptions.
- `creraces:remote_passive`: Configuration for external passive docs.

---

## 5. Starting Configuration
- `creraces:starting_abilities`: (List) IDs of abilities granted upon selection.
- `creraces:starting_items`: (List) IDs of items granted upon selection.
- `creraces:customization`: (List) Definitions for the Mirror GUI.

---

## 🎨 Example: Kitsune Pattern
Note how engine configuration is prefixed, while trait arrays use arbitrary custom names.

```json
{
  "creraces:name": "race.creraces.kitsune.name",
  "creraces:resource_type": "MANA",
  "creraces:can_fly": false,
  "kitsune_attributes": [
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

View the available trait components in the [[Traits]] documentation.
