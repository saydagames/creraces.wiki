# Races

Races are JSON files in `data/creraces/races/`.

> [!NOTE]
> Races follow the global [[Engine Formatting Standards|Home]].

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
- Sub-races: a selectable race whose parents aren't selectable is listed in the race menu; one with a selectable parent shows as that parent's sub-race. Sub-race lists page like the main menu, and a sub-race with sub-races of its own opens another level.
- `creraces:gstate`: The race's appearance: `"MALE"`, `"FEMALE"`, or `"BOTH"`. Players on Automatic, the default in the race menu, show it, and a `"BOTH"` race shows the one they prefer, set with the Prefers buttons under Automatic in the menu (masculine at first). A player who picks Masculine or Feminine in the menu keeps that pick whatever the race says.
- `creraces:state`: Development status: `"finished"`, `"new"`, `"unfinished"`, or `"experimental"`.

### Special Identity Flags
- `creraces:is_spirit`: (Boolean) Enables Spirit Realm interactions and Torii Gate usage.
- `creraces:is_mini`: (Boolean) Tags the player as mini (1:4), for mini-restricted abilities (`creraces:mini` in an ability's `creraces:race`) and mini builds. Size itself comes from `creraces:scale`.
- `creraces:is_large`: (Boolean) Tags the player as large (2:1), for large-restricted abilities (`creraces:large`) and large blocks.
- `creraces:is_aquatic`: (Boolean) Tags the player as aquatic. Grants Impaling vulnerability, stops pufferfish puffing up at them, and enables aquatic-only traits.
- `creraces:is_undead`: (Boolean) Tags the player as undead. Grants Smite vulnerability, inverted healing/harming potions, Poison/Regeneration immunity, and the Wither ignores them.

- `creraces:is_arthropod`: (Boolean) Tags the player as an arthropod: Bane of Arthropods hurts them more.

On 1.21.1 these players also count as `creraces:undead_player` / `creraces:aquatic_player` / `creraces:arthropod_player` when an entity type tag is checked. Add those to other tags to extend this.

---

## 2. Technical Reference
For a step-by-step guide on building a race from scratch, see the **[[Creating-Your-First-Race]]** tutorial.

### Core Configuration
- `creraces:scale`: Global size modifier. See [[Scaling]]. A scale that reads a state or resource follows it as it changes; a `change_size` holds until the race's own value for that scale moves.
- `creraces:dimension_scale`: (Object) A scale, in the same shape as `creraces:scale`, for each dimension ID it lists. It replaces `creraces:scale` while the player is in that dimension; in the fairy realm it also replaces the realm's usual enlargement. E.g. `{ "creraces:fairy_realm": { "base": 1.0, "height": 0.8 } }`.
- `creraces:resource_type`: `MANA`, `ENERGY`, `GRIT`, `RAGE`, `SOUL`, or `NONE`.
- `creraces:base_ap` / `base_ad` / `base_ah` / `base_cr`: Engine stats.

### UI & Documentation
- `creraces:splash_x/y/w/h` / `creraces:name_tex_x/y/w/h`: Selection screen placement, relative to the panel. Leave them out for the standard layout, made for 512x512 splash art (drawn at `-23, -26`, 220 square: as tall as the backdrop and centred on it, so wide art reaches over the frame) and 285x46 name art, the size of the open area in the title banner (drawn over it at `15, -38`, 142 by 23).
- `creraces:wiki_page` / `creraces:remote_description` / `creraces:remote_passive`: Wiki integration.

### Dimensional spawn
Used by race selection, default respawn, and [[Scaling]] in actions such as `creraces:teleport`.
- `creraces:selection_dimension`: (String) Dimension ID to send the player to when this race is first selected.
- `creraces:selection_pos`: (Object) `{ "x", "y", "z" }` coordinates for race selection teleport.
- `creraces:respawn_dimension`: (String) Dimension ID for default respawn when no bed/anchor is set.
- `creraces:respawn_pos`: (Object) `{ "x", "y", "z" }` default respawn position in that dimension.

### Faith
- `creraces:faith`: (Object) Lets the race gather believers. `prayer_value` ([[Scaling]], default `1`) is the faith one prayer gives at perfect living conditions, worked out for the owner. `milestone` (Number, or a list of faith amounts) is the spacing of ranks, or each rank's faith, and is only shown in the donation box status. What faith does is up to the race's traits, through `resource:faith`.

Believers are mobs in `#creraces:believers`, won with an Omamori (adults only) or born to believers. Once a day, while their owner is online, they walk to the owner's Donation Box to pray, giving faith by how well they live (bed, job, sleep, work, not crowded) and by what they think of their owner (villager gossip). A believer whose opinion falls too low gives up its faith. Other players can drop a coin in for a blessing. Sneak-clicking a box makes its owner's believers within `FAITH_SHRINE_SPACING` glow. Tuning is in the Faith section of [[Configuration]].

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

## 3. Origins Addons
Origins addons (datapacks, or jars and zips in `mods/`) become CreRaces races while the Origins mod isn't installed. Switched off with [[Configuration#origins_bridge_enabled|ORIGINS_BRIDGE_ENABLED]].
- Each origin in `origins:origin` becomes a race with the same ID: `impact` is the difficulty, the icon item the icon and portrait. Its powers become traits, passives and abilities: `primary`/`secondary` keys take A1/A2, and other key bindings such as attack become `creraces:on_key` traits. An `inventory` power becomes a `creraces:inventory`.
- Each further layer becomes a level of sub-races under every main-layer race, e.g. `foxboi_two:kitsune/origins_backgrounds/acolyte`.
- Origins' built-in origins come along as `origins:<name>` races when an addon's layer file names them, or always with [[Configuration#origins_builtins_always_shown|ORIGINS_BUILTINS_ALWAYS_SHOWN]]. The exception is the Human: `origins:human` is CreRaces' own `creraces:human`, which takes the further layers' sub-races in its place. A race file of your own with the same ID replaces a translated one.
- Powers that an addon's actions grant or revoke are switched on and off through a state, `<power>/granted`: the origin's own powers run until revoked, others only once granted, and `power` conditions follow the same state, or an item that gives the power; `power_type` conditions count powers on items too. `revoke_all_powers` switches off the powers the addon's own actions grant from that source; when the source is the origin itself, that means the origin's own powers.
- Powers an addon puts on items become item powers ([[Globals#item-powers]]) with the power's ID: Apoli's item data (`apoli:powers` on 1.21.1, the `Powers` tag on 1.20.1) and its `apoli:add_power` / `apoli:remove_power` loot functions work without Apoli. They are found in the items the addon's powers give and in its loot tables, item modifiers, recipes and functions. `has_power` and `power_count` item conditions become item filter keys. Keyed powers on an item run on the ability keys as `creraces:on_key` traits, and a built-in one runs its `origins:` ability with `creraces:use_ability`. Callbacks and starting equipment run with `creraces:on_power_gained` / `on_power_lost`, and resource bars show while the item works.
- An `entity_set` power becomes an entity set named after the power (`modify_entity_set` in [[Actions]]).
- Apoli's block material lists (`#apoli:material/<name>`) ship with CreRaces, copied from Apoli (MIT, by apace100), so `material` conditions and those tags work.
- What can't be translated is logged once per power: errors for unreadable data, warnings for features with no CreRaces match. Close translations are logged at info and listed in [[Origins-Bridge#approximations]].
- Commands an addon runs are rewritten to actions where possible, otherwise run at permission level 2, as Origins runs them.
