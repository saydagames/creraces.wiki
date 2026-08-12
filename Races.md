# Races

Races are defined via JSON files in `data/creraces/races/`. They serve as the central configuration for player identity, baseline stats, and available [[Traits]].

> [!NOTE]
> Races follow the global [[Engine Formatting Standards|Home]].

---

## 1. Prefixed Metadata & Identity

### Identity & Branding
- `creraces:name`: (Translatable) Display name of the race.
- `creraces:description`: (Translatable) Flavor text or summary of the race.
- `creraces:icon`: Texture path (e.g., `minecraft:textures/item/diamond.png`).
- `creraces:portrait`: Background portrait for the selection screen.
- `creraces:splash`: Featured splash art displayed in the GUI.
- `creraces:bg_texture`: Background texture for the race selection menu.
- `creraces:name_texture`: Optional texture overlay for the race title.

### Logic & Inheritance
- `creraces:parent_race`: (String) Inherits all fields/mechanics from another race ID. Ideal for single inheritance sub-races.
- `creraces:parent_races`: (Array) List of race IDs to inherit from. Parents are resolved in order (first parents have higher priority).
- `creraces:index`: (Double) Sorting index for the selection menu.
- `creraces:difficulty`: Difficulty rating (1-5) shown in the UI.
- `creraces:selectable`: (Boolean) If `false`, the race is hidden from the selection screen (abstract parent). Default: `true`.
- `creraces:gstate`: Forced gender state: `"MALE"`, `"FEMALE"`, or `"BOTH"`.
- `creraces:state`: Development status: `"FINISHED"`, `"NEW"`, `"UNFINISHED"`, or `"EXPERIMENTAL"`.

### Special Identity Flags
- `creraces:is_spirit`: (Boolean) Enables Spirit Realm interactions and Torii Gate usage.
- `creraces:is_tiny`: (Boolean) Adjusts hitbox and camera height for small races.
- `creraces:is_aquatic`: (Boolean) Tags the player as aquatic (MobType.WATER). Grants Impaling vulnerability and enables aquatic-only traits.
- `creraces:is_undead`: (Boolean) Tags the player as undead (MobType.UNDEAD). Grants Smite vulnerability, inverted healing/harming potions, and Poison/Regeneration immunity.

---

## 2. Technical Reference
For a step-by-step guide on building a race from scratch, see the **[[Creating-Your-First-Race]]** tutorial.

### Core Configuration
- `creraces:scale`: Global size modifier. See [[Scaling]].
- `creraces:resource_type`: `MANA`, `ENERGY`, `GRIT`, `RAGE`, `SOUL`, or `NONE`.
- `creraces:base_ap` / `base_ad` / `base_ah` / `base_cr`: Engine stats.

### UI & Documentation
- `creraces:splash_x/y/w/h` / `creraces:name_tex_x/y/w/h`: Selection screen dimensions.
- `creraces:wiki_page` / `creraces:remote_description` / `creraces:remote_passive`: Wiki integration.

### Dimensional spawn
Used by race selection, default respawn, and [[Scaling]] in actions such as `creraces:teleport`.
- `creraces:selection_dimension`: (String) Dimension ID to send the player to when this race is first selected.
- `creraces:selection_pos`: (Object) `{ "x", "y", "z" }` coordinates for race selection teleport.
- `creraces:respawn_dimension`: (String) Dimension ID for default respawn when no bed/anchor is set.
- `creraces:respawn_pos`: (Object) `{ "x", "y", "z" }` default respawn position in that dimension.

### Mechanics & Traits
- `creraces:passives`: Environmental behavioral flags. See [[Passives]].
- `creraces:starting_abilities` / `creraces:starting_items`: Initial gear/powers.
- `creraces:customization`: Mirror GUI definitions. See [[Customization]].
- `creraces:race_defaults`: Sub-race specific customization defaults.

- `creraces:traits`: (Array) Inline [[Traits]] attached to this race. Appended across the parent chain.
- Trait categories: Any top-level key without a `:` is a named trait category (e.g. `"passive"`). Appended across the parent chain. See [[Traits]].

- `creraces:enable_territory`: (Boolean) Opts this race into the territory system. Default: `false`.
- `creraces:faction_group`: (String) Groups multiple races under one shared faction with a single elected leader. Defaults to the race's own ID path if omitted.
- `creraces:territory_valid_biomes`: (List) Biome IDs, `#tag`s, or temperature comparisons (`temp>=X`, `temp<=X`, `temp>X`, `temp<X`) this race may claim. Empty = any biome.
- `creraces:territory_biome_threshold`: (Float, 0.0–1.0) Fraction of biome grid samples (4×4 per chunk) that must match `territory_valid_biomes` for a chunk to be claimable. Default: `0.5`.
- `creraces:territory_biome_preview`: (Boolean) Highlights claimable chunks by biome on the territory map. Default: `false`.

---

View the available trait components in the [[Traits]] documentation.
