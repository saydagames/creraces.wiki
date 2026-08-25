# Conditions

Conditions are logical tests that return `true` or `false`. They are used to control when [[Actions]] execute.

> [!NOTE]
> Conditions follow the global [[Engine Formatting Standards|Home]].

---

## Logical Operators

- `creraces:and` / `creraces:or`: Combines multiple conditions.
  - `conditions`: (List) A list of nested [[Conditions]].
- `creraces:not`: Inverts a condition.
  - `condition`: (Object) The condition to invert.

---

## Player State

- `creraces:race_equals`: Checks if the player is a specific race.
  - `race`: (String) Single race ID (e.g., `creraces:elf`).
  - `races`: (List) Multiple race IDs. Returns true if the player is any of these.
- `creraces:spirit`: (Boolean) True if the player is in the [[Spirit-Realm]].
  - `value`: Default: `true`.
- `creraces:is_spirit`: True if the player has the `creraces:is_spirit` physiological tag (i.e., is a spirit-type race). Distinct from `creraces:spirit`, which checks realm state.
  - `value`: (Boolean) Default: `true`.
- `creraces:morphed` / `creraces:flying`: Technical state flags for physics/transformation status.
  - `value`: (Boolean) Default: `true`.
  - `use_target`: (Boolean) Check the target entity instead of the player. (`flying` only). Default: `false`.
- `creraces:sneaking` / `creraces:on_ground` / `creraces:is_burning`: Checks movement or status.
  - `value`: (Boolean)
  - `use_target`: (Boolean) Check the target entity instead of the player. Default: `false`.
- `creraces:in_water` / `creraces:exposed_to_rain` / `creraces:in_sunlight`: Environmental status.
  - `value`: (Boolean)
  - `include_rain`: (Boolean) If `true`, `in_water` also returns true if the player is exposed to rain. (Only for `in_water`). Default: `false`.
  - **Note**: `exposed_to_rain` is "smart" and respects micro-block shelter.
- `creraces:is_moving`: Movement check.
  - `value`: (Boolean)
  - `threshold`: ([[Scaling]]) Movement speed required. Default: `0.1`.
  - `use_target`: (Boolean) Check the target entity instead of the player. Default: `false`.
- `creraces:attack_charged`: Checks if the player's attack cooldown is ready.
  - `threshold`: ([[Scaling]]) Target charge level (0.0 to 1.0). Default: `0.9`.

---

## Resources & Variables

- `creraces:resource_level`: Checks numerical player stats.
  - `resource`: (String) `mana`, `energy`, `grit`, `rage`, `soul`, `karma`, `coins`, `food`, `saturation`, `health`, `air`, `ap`, `ad`, `ah`, `cr`, `gstate`, `custom:<key>`, `state:<key>`.
  - **gstate values**: `0.0` (Masculine), `1.0` (Feminine).
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `>=`.
  - `value`: ([[Scaling]])
- `creraces:state_equals` / `creraces:state`: Checks a persistent state variable.
  - `state`: (String) State ID or `self`. (Defaults to `creraces:` namespace if none provided).
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `==`.
  - `value`: ([[Scaling]])
- `creraces:customization_equals`: Checks if a customization variable matches specific values.
  - `id`: (String) Customization ID (supports `race` and `gstate` aliases).
  - `values`: (List) List of accepted string values.
- `creraces:has_customization`: Checks if a customization variable is set and non-zero.
  - `id`: (String) Customization ID.
- `creraces:cooldown`: Checks current ability cooldowns.
  - `id` / `state`: (String) Ability ID.
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `<=`.
  - `value`: ([[Scaling]])
- `creraces:ability_level`: Checks the current level of an ability.
  - `id`: (String) Ability ID or `self`. Default: `self`.
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `>=`.
  - `value`: ([[Scaling]])
- `creraces:modulo`: Checks the remainder of a state variable. Excellent for parity checks (even/odd).
  - `state` / `id`: (String) State ID.
  - `divisor`: ([[Scaling]]) The number to divide by. Default: `2.0`.
  - `remainder`: ([[Scaling]]) The expected remainder. Default: `0.0`.
- `creraces:scaling_compare`: Compares any two dynamic values. Highly flexible for checking limits or comparing states.
  - `first`: ([[Scaling]]) The first value to compare.
  - `second`: ([[Scaling]]) The second value to compare.
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`, `%`. Default: `==`.
- `creraces:block_data`: Checks NBT data on a BlockEntity.
  - `key`: (String) NBT key. Use `owner` to check if the player matches the stored UUID.
  - `value`: ([[Scaling]]) Value to compare against.
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `==`.
  - `offset_x/y/z`: ([[Scaling]]) Position offset.
  - `use_interact_pos`: (Boolean) Base offset on `interact_pos`. Default: `true`.

---

## World & Environment

- `creraces:is_spirit_moon`: (Boolean) True during the 9th-night convergence.
  - `value`: Default: `true`.
- `creraces:biome` / `creraces:dimension`: Location-based checks.
  - `biome` / `tag`: (String) Biome ID or `#tag`.
  - `value`: (String) Dimension ID (e.g., `minecraft:the_nether`).
- `creraces:weather`: Current weather status.
  - `weather`: (String) `rain`, `thunder`, `clear`.
- `creraces:time` / `creraces:altitude`: Vertical or temporal checks.
  - `min` / `max`: ([[Scaling]])
- `creraces:biome_temperature`: Checks the base temperature of the player's current biome (Minecraft scale: ~0.0 cold to ~2.0 hot).
  - `min` / `max`: ([[Scaling]]) Temperature range. Default: unclamped.
- `creraces:is_block`: Checks for a specific block at an offset.
  - `block`: (String) ID or `#tag`.
  - `offset_x` / `offset_y` / `offset_z`: ([[Scaling]])
  - `use_interact_pos`: (Boolean) Base offset on right-clicked block. Default: `true`.
  - `absolute`: (Boolean) If true, uses offsets as absolute world coordinates. Default: `false`.
  - `math`: (String) Rounding mode for coordinates: `round`, `floor`, `ceil`. Default: `floor`.
  - `use_raycast`: (Boolean) Check the block the player is currently looking at instead of an offset position. Offsets are still applied relative to the hit block. Default: `false`.
  - `ray_range`: ([[Scaling]]) Max raycast distance when `use_raycast` is true. Default: `10.0`.
- `creraces:is_position`: Checks if the current position matches specific block coordinates.
  - `x` / `y` / `z`: ([[Scaling]]) Target coordinates (used as offset when not `absolute`).
  - `use_target`: (Boolean) Base position on target entity. Default: `false`.
  - `use_target_block`: (Boolean) Base position on `interact_pos`. Default: `false`.
  - `absolute`: (Boolean) Treat x/y/z as absolute world coordinates. Default: `true`.
  - `math`: (String) Rounding mode for player/base position: `round`, `floor`, `ceil`. Default: `floor`.
- `creraces:can_place_block`: Returns `true` if the target position is air (or replaceable) with no blocking entities.
  - `offset_x` / `offset_y` / `offset_z`: ([[Scaling]]) Position offset. Default: `0.0`.
  - `use_target`: (Boolean) Base position on target entity. Default: `false`.
  - `use_target_block`: (Boolean) Base position on `interact_pos`. Default: `false`.
  - `absolute`: (Boolean) Treat offsets as absolute world coordinates. Default: `false`.
  - `math`: (String) Rounding mode for player position: `round`, `floor`, `ceil`. Default: `round`.

---

## Presence & Targets

- `creraces:entity`: Checks properties of the target (or player if no target is present) entity.
  - `entity_type`: (String) Entity registry ID to match (e.g., `minecraft:zombie`).
  - `tag`: (String) Entity type tag to match (e.g., `#minecraft:raiders`).
  - `category`: (String) MobCategory to match (`monster`, `creature`, `ambient`, `water_creature`, `misc`).
  - `not_category`: (String) MobCategory to exclude.
  - `use_target`: (Boolean) If false and no target is present, checks the player. Default: `false`.
- `creraces:has_effect`: Presence of mob effects.
  - `effect`: (String) Mob effect ID.
  - `amplifier`: ([[Scaling]]) Minimum required level.
  - `use_target`: (Boolean) Check target instead of player.
- `creraces:distance`: Spatial gap between player and point or target.
  - `range` / `max`: ([[Scaling]]) Max distance allowed.
  - `x` / `y` / `z`: ([[Scaling]]) Target coordinates.
- `creraces:has_entities`: Proximity check for other entities.
  - `radius`: ([[Scaling]])
  - `targets`: See [[Target-Filter]].
- `creraces:entity_data`: Discrete check for internal engine-state variables or persistent NBT metadata.
  - `key`: (String) Registry ID for NBT or technical keyword for identity passives:
    - `spirit` / `is_spirit`: Returns `1.0` if the entity is physiologically a spirit.
    - `tiny` / `is_tiny`: Returns `1.0` if the entity is physiologically sub-standard size.
    - `minibuild` / `smallBuild`: Returns `1.0` if the player is in small-build mode.
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`.
  - `value`: ([[Scaling]])
  - `use_target`: (Boolean)

---

## Items & Equipment

- `creraces:wearing_armor` / `creraces:holding_item`: Equipment check.
  - `item` / `tag`: (String) Item ID or `#tag`.
  - `slot`: (String) `head`, `chest`, `legs`, `feet`, `any`. (Armor only).
  - `use_target`: (Boolean) Check target player instead. (Holding item only).
- `creraces:item_interaction`: Returns `true` if the player is holding the specified item in either hand.
  - `item`: (String) ID.
- `creraces:is_smeltable`: Returns `true` if the item in the player's main hand can be smelted.
- `creraces:has_enchantment`: Checks for enchantments on an item.
  - `enchantment`: (String) Enchantment ID.
  - `level`: ([[Scaling]]) Optional. Enchantment level to check against. If omitted, accepts any level (defaults to 1.0).
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `>=`.
  - `slot`: (String) `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`, inventory index, or `any`. Default: `any`.
  - `use_target`: (Boolean) Check target's items instead. Default: `false`.

---

## Territory & Factions

- `creraces:in_habitable_biome`: True if the player's current biome is in the `creraces:territory_valid_biomes` list for their race. Always `true` if the list is empty or territory is not enabled.
- `creraces:has_faction`: True if the player's race has territory enabled (`creraces:enable_territory: true`).
- `creraces:has_faction_group`: True if the player's race belongs to a faction group (`creraces:faction_group` is set).
- `creraces:is_faction_leader`: True if the player is the current elected leader of their faction group. Always `false` for races without a faction group.
- `creraces:in_claimed_territory`: True if the player's current chunk is claimed territory.
  - `scope`: (String) `own` (player's own faction), `allied` (own faction or ALLY diplomacy), `any`, `other` (claimed by a different race). Default: `own`.

---
*For execution logic, see [[Actions]].*
