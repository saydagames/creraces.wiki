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
  - `flag`: (String) `in_spirit_realm` (where the entity is), `spirit` (spirit race or flag, true anywhere), `mini_build`, `tiny`, `morphed`.
  - `value`: (Boolean) Default: `true`.
- `creraces:race`: True when the race is one of `races` (List): the race itself, any race descended from it, or a category (`creraces:spirit`, `creraces:tiny`, `creraces:aquatic`, `creraces:undead`) whose flag the race has.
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

- `creraces:sneaking` / `creraces:on_ground` / `creraces:flying` / `creraces:burning` / `creraces:in_water` / `creraces:exposed_to_rain` / `creraces:in_sunlight`: `value` (Boolean, default `true`). `exposed_to_rain` respects micro-block shelter. "In water or rain" is an `or` of `in_water` and `exposed_to_rain`.
- `creraces:moving`: `value` (Boolean, default `true`). `threshold`: ([[Scaling]]) Speed needed. Default: `0.1`.
- `creraces:attack_charged`: The caster's attack is charged; in `on_hit`, the swing that landed the hit was. `threshold`: ([[Scaling]]) 0.0 to 1.0. Default: `0.9`.
- `creraces:has_effect`: The entity has `effect`. Its strength and time left are compared with `compare` and the `effect()` stat.
- `creraces:has_item`: Equipment check.
  - `slot`: (String) `mainhand`, `offhand`, `hands`, `head`, `chest`, `legs`, `feet`, `armor`, `any`, or an inventory index. Default: `hands`.
  - `item`: (String) ID or `#tag` a stack must match.
  - `not_item`: (String) ID or `#tag` a (non-empty) stack must not match, e.g. any armor that isn't light.
  - `repaired_with`: (String) ID or `#tag` of an item that repairs the stack in an anvil, which is how armor and tools show their material: `minecraft:iron_ingot` matches iron and chainmail armor and iron tools, from any mod.
  - With neither, any non-empty stack counts.
- `creraces:smeltable`: The caster's item in `slot` (default `mainhand`) has a smelting recipe.
- `creraces:entity_type`: What kind of entity it is. Every given key must match.
  - `entity_type`: (String) Entity ID or `#tag`. On 1.21.1, undead and aquatic players also match tags through their stand-in types (see [[Races#special-identity-flags]]).
  - `category` / `not_category`: (String) Mob category: `monster`, `creature`, `ambient`, `water_creature`, `misc`.
  - `mob_type`: (String) `undead`, `aquatic`, `illager`, `arthropod`. Undead and aquatic players match too.
- `creraces:entity_data`: Compares a persistent-data `key` with `value` ([[Data-Values]]). Without `value`, `==` checks the key exists and `!=` that it doesn't. Non-numeric types support only `==` / `!=`.
- `creraces:target_filter`: The entity passes `targets` (a [[Target-Filter]]), e.g. `["allies"]`.
- `creraces:distance`: The entity is within `radius` ([[Scaling]], default `5`) of `position`.

---

## World & Location
Location conditions check where the entity is.

- `creraces:biome`: `biome` is a biome ID or `#tag`.
- `creraces:biome_temperature`: Base temperature (about 0 cold to 2 hot) between `min` and `max` ([[Scaling]]), both inclusive.
- `creraces:dimension`: `dimension` is a dimension ID.
- `creraces:weather`: `weather` is `rain`, `thunder` or `clear`.
- `creraces:time`: Time of day between `min` and `max` ([[Scaling]]). Default: `0` / `24000`.
- `creraces:spirit_moon`: The 9th-night convergence. `value` (Boolean, default `true`).
- `creraces:block`: The block at `position` matches `block` (ID or `#tag`).
- `creraces:can_place_block`: `position` is air or replaceable, with no entity in the way.
- `creraces:same_position`: `position` and `to` are the same block, e.g. the interacted block and a stored node: `{ "position": { "from": "block" }, "to": { "from": "origin", "x": "state:node_x", ... } }`.
- `creraces:block_data`: Compares a `key` in the block entity's data at `position` with `value` ([[Data-Values]]), e.g. an owner UUID.
- `creraces:has_entities`: Any entity around `position`. Takes the same keys as `aoe` (`radius`, `shape`, `targets`, `condition`, ...). Default `targets`: `["enemies"]`.

---

## Events
These read the event that triggered the running trait (see [[Traits]]). Outside such an event they are false.

- `creraces:damage_type`: The damage of an `on_hurt`, `on_death`, `on_hit` or `damage_multiplier` is `damage_type` (ID or `#tag`, e.g. `#minecraft:is_fire`).
- `creraces:event_item`: The item of an `on_item_pickup` or `item_interaction` matches `item` and/or doesn't match `not_item`.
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
