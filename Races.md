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
- `creraces:parent_races`: (List) Race IDs to inherit every field and mechanic from, e.g. `["creraces:fairy"]`. Parents are resolved in order (earlier parents have higher priority).
- Inheritance copies every parent field except `creraces:selectable`, `creraces:parent_races` and `creraces:index`. Child objects are merged key by key, trait lists, starting abilities/items and trait categories are appended, `creraces:customization` entries are merged by `id`, and any other field in the child replaces the parent's.
- `creraces:index`: (Double) Sorting index for the selection menu.
- `creraces:difficulty`: Difficulty rating shown in the UI, `0` to `4` (one `difficulty_<n>` texture each); anything else shows as `0`. Default: `0`.
- `creraces:selectable`: (Boolean) If `false`, the race is hidden from the selection screen (abstract parent). Default: `true`.
- `creraces:gstate`: Forced gender state: `"MALE"`, `"FEMALE"`, or `"BOTH"`.
- `creraces:state`: Development status: `"finished"`, `"new"`, `"unfinished"`, or `"experimental"`.

### Special Identity Flags
- `creraces:is_spirit`: (Boolean) Enables Spirit Realm interactions and Torii Gate usage.
- `creraces:is_tiny`: (Boolean) Tags the player as tiny, for tiny-restricted abilities (`creraces:tiny` in an ability's `creraces:race`) and the `is_tiny` entity-data keyword. Size itself comes from `creraces:scale`.
- `creraces:is_aquatic`: (Boolean) Tags the player as aquatic. Grants Impaling vulnerability, stops pufferfish puffing up at them, and enables aquatic-only traits.
- `creraces:is_undead`: (Boolean) Tags the player as undead. Grants Smite vulnerability, inverted healing/harming potions, Poison/Regeneration immunity, and the Wither ignores them.

1.20.1 applies these through MobType. 1.21.1 has no MobType, so these players also count as a stand-in entity type whenever an entity type tag is checked: `creraces:undead_player` (in `#minecraft:undead`) and `creraces:aquatic_player` (in `#minecraft:aquatic` and `#minecraft:not_scary_for_pufferfish`). Add them to other entity type tags to extend this.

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
- Passives: Behavioral flags such as `creraces:immune_to_knockback` or `creraces:no_hunger`, written as root-level fields. See [[Passives]].
- `creraces:starting_abilities` / `creraces:starting_items`: Initial gear/powers.
- `creraces:customization`: Mirror GUI definitions. See [[Customization]].
- `creraces:race_defaults`: Sub-race specific customization defaults.

- `creraces:traits`: (Array) Inline [[Traits]] attached to this race. Appended across the parent chain.
- Trait categories: Any top-level key without a `:` is a named trait category (e.g. `"passive"`). Appended across the parent chain. See [[Traits]].
- `creraces:overlay_bars`: (Array) HUD bars for states, cooldowns or resources. Appended across the parent chain. See [[Abilities#hud-overlay-bars]].

- `creraces:enable_territory`: (Boolean) Opts this race into the territory system. Default: `false`.
- `creraces:territory_valid_biomes`: (List) Biome IDs, `#tag`s, or temperature comparisons (`temp>=X`, `temp<=X`, `temp>X`, `temp<X`) this race may claim. Empty = any biome.
- `creraces:territory_biome_threshold`: (Float, 0.0–1.0) Fraction of biome grid samples (4×4 per chunk) that must match `territory_valid_biomes` for a chunk to be claimable. Default: `0.5`.
- `creraces:territory_biome_preview`: (Boolean) Highlights claimable chunks by biome on the territory map. Default: `false`.

---

View the available trait components in the [[Traits]] documentation.
