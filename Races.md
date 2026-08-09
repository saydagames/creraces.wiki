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
- `creraces:resource_type`: `MANA`, `ENERGY`, `GRIT`, `RAGE`, `SOUL`, `STACKS`, or `NONE`.
- `creraces:base_ap` / `base_ad` / `base_ah` / `base_cr`: Engine stats.

### UI & Documentation
- `creraces:splash_x/y/w/h` / `creraces:name_tex_x/y/w/h`: Selection screen dimensions.
- `creraces:wiki_page` / `creraces:remote_description` / `creraces:remote_passive`: Wiki integration.

### Dimensional spawn
Used by race selection, default respawn, and [[Scaling|race:respawn_*]] in actions such as `creraces:teleport`.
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

- `creraces:enable_territory`: (Boolean) Enables the clan territory system for this race. When `false` (default), any `creraces:claim_territory` action will silently do nothing. Set to `true` for races that use chunk claiming mechanics.
- `creraces:territory_valid_biomes`: (List) Biome IDs or `#tag`s this race may claim. Empty = any biome. Used by `creraces:claim_territory` and `creraces:in_habitable_biome`.
- `creraces:territory_biome_preview`: (Boolean) If `true`, the territory map highlights chunks by biome validity. Default: `false`.
- `creraces:faction_group`: (String) Shared faction identifier across related races. All races with the same group string are treated as one faction with a single elected leader. Claim, unclaim, and diplomacy actions are leader-only. Inherited by child races via `creraces:parent_race`.

---

View the available trait components in the [[Traits]] documentation.
