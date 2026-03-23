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

- `creraces:morphed` / `creraces:spirit` / `creraces:flying`: Checks binary states.
  - `value`: (Boolean) Expected state. Default: `true`.
- `creraces:sneaking` / `creraces:on_ground` / `creraces:is_burning`: Checks movement or status.
  - `value`: (Boolean)
- `creraces:in_water` / `creraces:exposed_to_rain` / `creraces:in_sunlight`: Environmental status.
  - `value`: (Boolean)
  - **Note**: `exposed_to_rain` is "smart" and respects micro-block shelter.
- `creraces:is_moving`: Movement check.
  - `value`: (Boolean)
  - `threshold`: ([[Scaling]]) Movement speed required. Default: `0.1`.
  - **Note**: Only checks horizontal (X/Z) velocity.
- `creraces:attack_charged`: Checks if the player's attack cooldown is ready.
  - `threshold`: ([[Scaling]]) Target charge level (0.0 to 1.0). Default: `0.9`.

---

## Resources & Variables

- `creraces:resource_level`: Checks numerical player stats.
  - `resource`: (String) `mana`, `energy`, `grit`, `rage`, `soul`, `karma`, `stacks`, `coins`, `soul`, `ap`, `ad`, `ah`, `cr`, `custom:<key>`.
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `>=`.
  - `value`: ([[Scaling]])
- `creraces:state`: Checks a persistent state variable.
  - `state`: (String) State ID or `slot`.
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `==`.
  - `value`: ([[Scaling]])
- `creraces:cooldown`: Checks current ability cooldowns.
  - `id` / `ability`: (String) Ability ID.
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `<=`.
  - `value`: ([[Scaling]])
- `creraces:entity_data`: Checks NBT/persistent data on the entity.
  - `key`: (String) NBT key. Supports special keys: `minibuild`, `smallBuild`.
  - `operator`: (String) `>=`, `<=`, `>`, `<`, `==`, `!=`. Default: `>=`.
  - `value`: ([[Scaling]])
  - `use_target`: (Boolean) Check the target entity instead of the player.

---

## World & Environment

- `creraces:biome` / `creraces:dimension`: Location-based checks.
  - `biome` / `tag`: (String) Biome ID or `#tag`.
  - `value`: (String) Dimension ID (e.g., `minecraft:the_nether`).
- `creraces:weather`: Current weather status.
  - `weather`: (String) `rain`, `thunder`, `clear`.
- `creraces:time` / `creraces:altitude`: Vertical or temporal checks.
  - `min` / `max`: ([[Scaling]])
- `creraces:is_block`: Checks for a specific block at an offset.
  - `block`: (String) ID or `#tag`.
  - `offset_x` / `offset_y` / `offset_z`: ([[Scaling]])
  - `use_interaction_pos`: (Boolean) Base offset on right-clicked block. Default: `true`.
  - `absolute`: (Boolean) If true, uses offsets as absolute world coordinates. Default: `false`.

---

## Presence & Targets

- `creraces:has_effect`: Presence of mob effects.
  - `effect`: (String) Mob effect ID.
  - `amplifier`: ([[Scaling]]) Minimum required level.
  - `use_target`: (Boolean) Check target instead of player.
- `creraces:distance`: Spatial gap between player and point or target.
  - `range`: ([[Scaling]]) Max distance allowed.
  - `x` / `y` / `z`: ([[Scaling]]) Target coordinates.
- `creraces:has_entities`: Proximity check for other entities.
  - `radius`: ([[Scaling]])
  - `targets`: See [[Target-Filter]].

---

## Items & Equipment

- `creraces:wearing_armor` / `creraces:holding_item`: Equipment check.
  - `item` / `tag`: (String) Item ID or `#tag`.
  - `slot`: (String) `head`, `chest`, `legs`, `feet`, `any`. (Armor only).
  - `use_target`: (Boolean) Check target player instead. (Holding item only).
- `creraces:item_interaction`: Returns `true` if the player is holding the specified item in either hand.
  - `item`: (String) ID.
- `creraces:is_smeltable`: Returns `true` if the item in the player's main hand can be smelted.
