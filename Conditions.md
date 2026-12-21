# Conditions

Conditions are logical tests that return `true` or `false`. They are used to control when [[Actions]] execute.

> [!NOTE]
> Conditions follow the global [[Engine Formatting Standards|Home]].

## Shared Rules
- **Operators**: comparing conditions take `operator`: `==`, `!=`, `>`, `>=`, `<`, `<=`. Default: `==`. `==` and `!=` allow a 0.001 difference. An unknown operator is reported at load time and the condition never passes.
- **Entity**: conditions about an entity take `entity`: `self` or `target`. Unless noted, they check the target when there is one and the caster otherwise, so inside `aoe` or `on_hit` they look at the target. Conditions about race data (flags, race, customizations) check the caster unless `entity` is `target`.
- **Numbers**: every stored number (states, cooldowns, resources, ability levels, attributes, effect strength, height, ...) is a [[Scaling]] stat, so `compare` is the one way to check a number.
- **Positions**: block conditions take a `position` (see [[Positions]]), the caster's feet by default.

---

## Logical Operators

- `creraces:and` / `creraces:or`: Combines `conditions` (List).
- `creraces:not`: Inverts `condition`.

---

## Race Data

- `creraces:flag`: Checks a flag. Checks the caster by default; mobs carry flags as `creraces:<flag>` tags.
  - `flag`: (String) `in_spirit_realm` (where the entity is), `spirit` (spirit race or flag, true anywhere), `mini_build`, `mini_build_full_scale`, `large_build`, `mini` and `large` (also true for a mini or large race, or a size potion holding the player at that size), `morphed`.
  - `value`: (Boolean) Default: `true`.
- `creraces:race`: True when the race is one of `races` (List): the race itself, any race descended from it, or a category (`creraces:spirit`, `creraces:mini`, `creraces:large`, `creraces:aquatic`, `creraces:undead`, `creraces:arthropod`) whose flag the race has.
- `creraces:customization`: Checks a customization. An unset key reads as the race's default.
  - `customization`: (String) Customization ID.
  - `values`: (List) Accepted values. Without it, true when the key is set and not `0`.

---

## Values

- `creraces:compare`: Compares two [[Scaling]] values: `value` with `to` (default `0`), using `operator`.
  - A state: `{ "type": "creraces:compare", "value": "state:fox_form", "to": 1 }`
  - A resource: `{ "value": "resource:mana", "operator": ">=", "to": 20 }`
  - A cooldown or ability level: `"cooldown:dash"`, `"ability_level:self"`
  - An effect's strength on the target: `{ "value": { "scales_with": "effect(minecraft:poison, amplifier)", "entity": "target" }, "operator": ">=", "to": 2 }`
  - Height: `{ "value": "position(self, y)", "operator": ">", "to": 100 }`
- `creraces:modulo`: Whole-number check, e.g. even/odd: `value` mod `divisor` == `remainder`.
  - `value`: ([[Scaling]]) e.g. `state:rat_tunnels`.
  - `divisor`: ([[Scaling]]) Default: `2`.
  - `remainder`: ([[Scaling]]) Default: `0`.

---

## Entity State

- `creraces:sneaking` / `creraces:sprinting` / `creraces:on_ground` / `creraces:flying` / `creraces:burning` / `creraces:in_water` / `creraces:exposed_to_rain` / `creraces:in_sunlight`: `value` (Boolean, default `true`). `exposed_to_rain` respects mini-block shelter. Both `exposed_to_rain` and `in_sunlight` are false while the entity holds an umbrella in either hand. "In water or rain" is an `or` of `in_water` and `exposed_to_rain`.
- `creraces:moving`: `value` (Boolean, default `true`). `threshold`: ([[Scaling]]) Speed needed. Default: `0.1`.
- `creraces:climbing` / `creraces:horizontal_collision` / `creraces:in_powder_snow` / `creraces:riding` / `creraces:has_passengers` / `creraces:can_fly` / `creraces:tamed` / `creraces:can_glide` / `creraces:possessing` / `creraces:possessed`: `value` (Boolean, default `true`). `possessing` is a spirit inside a body; `possessed` is that body. `can_fly` is being allowed to fly (creative flight); `can_glide` is wearing a working elytra, unless the race has `cannot_glide`.
- `creraces:attack_charged`: The caster's attack is charged; in `on_hit`, the swing that landed the hit was. `threshold`: ([[Scaling]]) 0.0 to 1.0. Default: `0.9`.
- `creraces:has_effect`: The entity has `effect`. Its strength and time left are compared with `compare` and the `effect()` stat.
- `creraces:has_item`: Equipment check.
  - `slot`: (String) `mainhand`, `offhand`, `hands`, `head`, `chest`, `legs`, `feet`, `armor`, `any` (everything worn or held), `inventory` (every inventory slot, armor and offhand included), or an inventory index. Default: `hands`.
  - `item`: (String) ID or `#tag` a stack must match.
  - `not_item`: (String) ID or `#tag` a (non-empty) stack must not match, e.g. any armor that isn't light.
  - `repaired_with`: (String) ID or `#tag` of an item that repairs the stack in an anvil, which is how armor and tools show their material: `minecraft:iron_ingot` matches iron and chainmail armor and iron tools, from any mod.
  - Any key of the item filter below.
  - `count`: ([[Scaling]]) Adds up the matching items and compares them using `operator` (default `>=`), e.g. at least 16 arrows in the `inventory` slot.
  - With no filter, any non-empty stack counts.
- **Item filter**, shared by `has_item`, `using_item` and `event_item`: `item` / `not_item` (ID or `#tag`), `min_count`, and the flags `food`, `block`, `fuel`, `fireproof`, `damageable`, `equippable`, `enchanted`, `enchantable` and `on_cooldown` (Boolean each), `enchantment` with `min_level` (default `1`), `min_durability` / `max_durability` (uses left), `min_relative_durability` / `max_relative_durability` (the share of uses left, `0` to `1`), `min_harvest_level` / `max_harvest_level` (a tool's tier: wood and gold `0` up to netherite `4`), `nbt` (SNBT the item's own data must include), `power` (an item power the item carries) and `min_powers` / `max_powers` (how many it carries). With `power_slot`, the last three count only the powers for that slot. Only the keys given are checked.
- `creraces:has_power`: Something the entity wears or holds gives it the item power `power` (see [[Globals#item-powers]]).
- `creraces:using_item`: The entity is using an item (eating, drawing a bow, blocking, ...) that passes the item filter.
- `creraces:using_effective_tool`: The tool in hand is the right one for the block under the crosshair.
- `creraces:smeltable`: The caster's item in `slot` (default `mainhand`), or with `event_item: true` the event's item, has a smelting recipe.
- `creraces:entity_type`: What kind of entity it is. Every given key must match.
  - `entity_type`: (String) Entity ID or `#tag`. On 1.21.1, undead and aquatic players also match tags through their stand-in types (see [[Races#special-identity-flags]]).
  - `category` / `not_category`: (String) Mob category: `monster`, `creature`, `ambient`, `water_creature`, `misc`.
  - `mob_type`: (String) `undead`, `aquatic`, `illager`, `arthropod`. Undead, aquatic and arthropod players match too.
- `creraces:in_block`: Any block the entity's body touches is `block` (ID, `#tag`, or a list of them), e.g. caught in a cobweb.
- `creraces:entity_data`: Compares a persistent-data `key` with `value` ([[Data-Values]]). Without `value`, `==` checks the key exists and `!=` that it doesn't. Non-numeric types support only `==` / `!=`.
- `creraces:target_filter`: The entity passes `targets` (a [[Target-Filter]]), e.g. `["allies"]`.
- `creraces:distance`: The entity is within `radius` ([[Scaling]], default `5`) of `position`, or with `operator` its distance is compared with `value`. `shape` measures a `sphere` (a straight line, the default), a `cube` (the largest axis) or a `star` (the axes added up), over `axes` (default `["x", "y", "z"]`). With `dimension_scaled`, the position's `x` and `z` are overworld coordinates, scaled to the entity's dimension.
- `creraces:gamemode`: The player is in `gamemode`: `survival`, `creative`, `adventure` or `spectator`.
- `creraces:in_entity_set`: The entity (the target by default) is in the caster's entity set `set`. The `entity_set:<set>` stat ([[Scaling]]) gives the set's size.
- `creraces:command_tag`: The entity has the `/tag` `tag`, or any tag without one.
- `creraces:nbt`: The entity's saved data includes `nbt` (SNBT), as `/execute if data` checks.
- `creraces:has_blocks`: Blocks within `radius` (default `1`) of the entity's feet that are `block` (ID, `#tag` or list), counted over a `cube`, `sphere` or `star` (`shape`) and compared with `count` ([[Scaling]], default `1`) using `operator` (default `>=`).
- `creraces:looking_at`: What the entity looks at within `distance` ([[Scaling]], default `5`): one of `hit_block` (IDs or `#tags`), or a creature `hit_entity` (a condition, with it as the target) holds for. With neither, any block.
- `creraces:block_collision`: The entity's body, moved by `offset_x` / `offset_y` / `offset_z` times its size (whole blocks with `offset_in_blocks`), runs into a block, or into one of `block` (IDs or `#tags`) when given.
- `creraces:scoreboard`: The entity's score in `objective`, compared with `value` ([[Scaling]]) using `operator`. False without a score.
- `creraces:predicate`: The datapack predicate `predicate` passes for the entity. Server only.
- `creraces:advancement`: The caster has made `advancement`. Server only.
- `creraces:command_result`: What `command` returns, run as the caster with their own permissions and without output, at `position` ([[Positions]]) when given, compared with `value` ([[Scaling]]) using `operator`. `permission_level` works as on `creraces:command`. Server only.
- Caster and target together: `creraces:same_entity` (they are one), `creraces:can_see` (a clear line between their eyes), `creraces:is_owner` (the target is the caster's pet), `creraces:targeting` (the target mob is after the caster), `creraces:last_attacker` (the caster was the last to hurt the target; with `entity: "self"` the target was the last to hurt the caster), `creraces:riding_target` (the caster rides the target; with `recursive`, anywhere in the stack) and `creraces:facing` (the dot product of the caster's look and the target's facing, compared with `value` using `operator`: `1` the same way, `-1` towards each other).

---

## World & Location
Location conditions check where the entity is.

- `creraces:biome`: `biome` is a biome ID or `#tag`; `precipitation` (`rain`, `snow` or `none`) is what falls there in bad weather; `humid` (Boolean) is a downfall above `0.85`, as in jungles and swamps. Any of them.
- `creraces:biome_temperature`: Base temperature (about 0 cold to 2 hot) between `min` and `max` ([[Scaling]]), both inclusive.
- `creraces:dimension`: `dimension` is a dimension ID.
- `creraces:weather`: `weather` is `rain`, `thunder` or `clear`.
- `creraces:time`: Time of day between `min` and `max` ([[Scaling]]). Default: `0` / `24000`.
- `creraces:spirit_moon`: The 9th-night convergence. `value` (Boolean, default `true`).
- `creraces:block`: The block at `position` matches `block` (ID or `#tag`, or a list of them).
- `creraces:can_place_block`: `position` is air or replaceable, with no entity in the way.
- `creraces:block_property`: A `property` of the block at `position`. Yes/no, compared with `value` (default `true`): `replaceable`, `solid`, `opaque`, `sturdy` (its top), `sky` (open to it), `block_entity`, `waterlogged`, `waterloggable` (can hold water), `attachable` (a neighbour offers it a full face, as a torch needs). Numbers, compared with `value` ([[Scaling]]) using `operator`: `hardness`, `blast_resistance`, `light`, `block_light`, `sky_light`, `slipperiness`, `y`.
- `creraces:block_state`: The block at `position` has every one of `properties`, e.g. `{ "lit": "true" }`.
- `creraces:fluid`: There is fluid at `position`: `fluid` (ID or `#tag`, e.g. `#minecraft:water`; any without it), and with `source` a source block (`true`) or flowing (`false`). Waterlogged blocks count.
- `creraces:adjacent_blocks`: How many of the six blocks touching `position` are `block` (ID, `#tag`, or a list), compared with `count` ([[Scaling]], default `1`) using `operator`.
- `creraces:same_position`: `position` and `to` are the same block, e.g. the interacted block and a stored node: `{ "position": { "from": "block" }, "to": { "from": "origin", "x": "state:node_x", ... } }`.
- `creraces:block_data`: Compares a `key` in the block entity's data at `position` with `value` ([[Data-Values]]), e.g. an owner UUID. With `nbt` (SNBT) instead, the data includes that.
- `creraces:has_entities`: Entities around `position`, at least one by default; `count` ([[Scaling]]) and `operator` compare how many. Takes the same keys as `aoe` (`radius`, `shape`, `targets`, `condition`, ...). Default `targets`: `["enemies"]`.

---

## Events
These read the event that triggered the running trait (see [[Traits]]). Outside such an event they are false.

- `creraces:damage_type`: The damage of an `on_hurt`, `on_death`, `on_hit` or `damage_multiplier` is `damage_type` (ID or `#tag`, e.g. `#minecraft:is_fire`).
- `creraces:damage_source`: What dealt the event's damage is `entity_type` (ID or `#tag`): the projectile or attacker that hit, or with `direct: false` whoever caused it, such as an arrow's shooter.
- `creraces:event_item`: The item of an `on_item_pickup`, `on_item_use`, `on_block_break` (the tool), `on_interacted_with` (what the other player holds) or `item_interaction`, or the food a `food_multiplier` is checked for, passes the item filter (see [[#entity-state]]).
- `creraces:event_ability`: The ability of an `on_ability_use` is `ability`.

---

## Territory & Factions

- `creraces:in_habitable_biome`: The player's biome is in their race's `creraces:territory_valid_biomes`. Always true for an empty list.
- `creraces:has_faction`: The player's race has a faction.
- `creraces:faction_leader`: The player is their race's elected leader.
- `creraces:in_claimed_territory`: The entity's chunk is claimed.
  - `scope`: (String) `own` (the caster's race), `allied` (own or an ally's), `other`, `any`. Default: `own`.

---
*For execution logic, see [[Actions]].*
