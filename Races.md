# Races

Races are JSON files in `data/<namespace>/races/`; the file `data/mypack/races/gnome.json` is the race `mypack:gnome`.

---

## 1. Prefixed Metadata & Identity

### Identity & Branding
- `creraces:name`: (Text) Display name of the race: a lang key, or a JSON text component.
- `creraces:description`: (Text) Flavor text or summary of the race.
- `creraces:passive`: (Text) The Passive page of the race details, unless the race's wiki page has one.
- `creraces:icon`: Texture path (e.g., `minecraft:textures/item/diamond.png`), or an item ID (`minecraft:diamond`), drawn as the item.
- `creraces:portrait`: Background portrait for the selection screen. Also a texture or an item ID.
- `creraces:splash`: Featured splash art displayed in the GUI.
- `creraces:bg_texture`: Background texture for the race selection menu.
- `creraces:name_texture`: Optional texture overlay for the race title.

### Logic & Inheritance
- `creraces:parent_races`: (List) Race IDs to inherit every field and mechanic from, e.g. `["creraces:fairy"]`. Parents are resolved in order (earlier parents have higher priority).
- Inheritance copies every parent field except `creraces:selectable`, `creraces:parent_races` and `creraces:index`. Child objects are merged key by key (except text components in `creraces:name`, `creraces:description` and `creraces:passive`, which replace the parent's), trait lists, starting abilities/items and trait categories are appended, `creraces:customization` entries are merged by `id`, and any other field in the child replaces the parent's.
- `creraces:index`: (Double) Sorting index for the selection menu.
- `creraces:difficulty`: Difficulty rating shown in the UI, `0` to `4` (one `difficulty_<n>` texture each); anything else shows as `0`. Default: `0`.
- `creraces:skill_wheel`: (Object) Ratings for the skill wheel behind the race page's Traits button, display only: `damage`, `toughness`, `crowd_control`, `mobility` and `utility`, each `0` to `3`. A number is where the race starts (green); `{ "base": 1, "potential": 3 }` adds how far it can grow (purple). Missing keys are `0`, and a race without the entry has no Traits button.
- `creraces:selectable`: (Boolean) If `false`, the race is hidden from the selection screen (abstract parent). Default: `true`.
- `creraces:parent_only`: (Boolean) If `true`, the race never loads; it is only there for other races to list in `creraces:parent_races`. Those races drop it from their parents, so they stand on their own in the race menu. Not inherited. Default: `false`.
- Sub-races: a selectable race with a selectable parent shows as that parent's sub-race; one whose parents aren't selectable is listed on its own.
- `creraces:gstate`: The race's appearance: `"MALE"`, `"FEMALE"`, or `"BOTH"` (the player's preference). A player who picks one in the race menu keeps it.
- `creraces:state`: Development status: `"finished"`, `"new"`, `"unfinished"`, or `"experimental"`.

### Identity Flags
`creraces:is_spirit`, `is_mini`, `is_large`, `is_aquatic`, `is_undead` and `is_arthropod` mark what kind of race it is. They are passives; see [Identity Flags](Passives#identity-flags).

---

## 2. Technical Reference
For a step-by-step guide on building a race from scratch, see the **[[Creating-Your-First-Race]]** tutorial.

### Core Configuration
- `creraces:scale`: Global size modifier. See [[Scaling]]. A scale that reads a state or resource follows it as it changes; a `change_size` holds until the race's own value for that scale moves.
- `creraces:dimension_scale`: (Object) A scale, in the same shape as `creraces:scale`, for each dimension ID it lists. It replaces `creraces:scale` while the player is in that dimension; in the fairy realm it also replaces the realm's usual enlargement. E.g. `{ "creraces:fairy_realm": { "base": 1.0, "height": 0.8 } }`.
- `creraces:resource_type`: `MANA`, `ENERGY`, `GRIT`, `RAGE`, `SOUL`, or `NONE`.
- `creraces:base_ap` / `base_ad` / `base_ah` / `base_cr`: Engine stats.

### UI & Documentation
- `creraces:splash_x/y/w/h` / `creraces:name_tex_x/y/w/h`: Selection screen placement, relative to the panel. Leave them out for the standard layout, made for 512×512 splash art and 285×46 name art.
- `creraces:wiki_page` / `creraces:remote_description` / `creraces:remote_passive`: Wiki integration.

### Dimensional spawn
Used by race selection, default respawn, and [[Scaling]] in actions such as `creraces:teleport`.
- `creraces:selection_dimension`: (String) Dimension ID to send the player to when this race is first selected.
- `creraces:selection_pos`: (Object) `{ "x", "y", "z" }` coordinates for race selection teleport.
- `creraces:respawn_dimension`: (String) Dimension ID for default respawn when no bed/anchor is set.
- `creraces:respawn_pos`: (Object) `{ "x", "y", "z" }` default respawn position in that dimension.

### Faith
- `creraces:faith`: (Object) Lets the race gather believers (mobs in `#creraces:believers`) who pray at its donation boxes. `prayer_value` ([[Scaling]], default `1`) is the faith one prayer gives at perfect living conditions, worked out for the owner. `milestone` (Number, or a list of faith amounts) is the spacing of ranks, or each rank's faith, shown in the donation box status. What faith does is up to the race's traits, through `resource:faith`. Tuning is in the [Faith](Configuration#faith) settings.

### Mechanics & Traits
- Passives: Behavioral flags such as `creraces:immune_to_knockback` or `creraces:no_hunger`, written as root-level fields. See [[Passives]].
- `creraces:starting_abilities` / `creraces:starting_items`: Initial gear/powers.
- `creraces:customization`: Mirror GUI definitions. See [[Customization]].
- `creraces:race_defaults`: Sub-race specific customization defaults.

- `creraces:traits`: (Array) Inline [[Traits]] attached to this race. Appended across the parent chain.
- Trait categories: Any top-level key without a `:` is a named trait category (e.g. `"passive"`). Appended across the parent chain. See [[Traits]].
- `creraces:overlay_bars`: (Array) HUD bars for states, cooldowns or resources. Appended across the parent chain. See [HUD Overlay Bars](Abilities#hud-overlay-bars).

- `creraces:enable_territory`: (Boolean) Opts this race into the territory system. Default: `false`.
- `creraces:territory_valid_biomes`: (List) Biome IDs, `#tag`s, or temperature comparisons (`temp>=X`, `temp<=X`, `temp>X`, `temp<X`) this race may claim. Empty = any biome.
- `creraces:territory_biome_threshold`: (Float, 0.0–1.0) Fraction of biome grid samples (4×4 per chunk) that must match `territory_valid_biomes` for a chunk to be claimable. Default: `0.5`.
- `creraces:territory_biome_preview`: (Boolean) Highlights claimable chunks by biome on the territory map. Default: `false`.

Origins addons can become races too; see [[Origins-Bridge]].
