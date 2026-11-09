# Passives

Passives (or "Behavioral Flags") are hardcoded engine properties intrinsic to a race. Unlike [[Traits]], which are modular components, passives are defined as **root-level** properties within the race JSON and interact directly with vanilla Minecraft mechanics.

> [!NOTE]
> All passives follow the global [[Engine Formatting Standards|Home]] and use the `creraces:` namespace.

---

## Behavioral Flags

### Breathing & Environmental
- `creraces:can_breathe_underwater`: (Boolean) Breathes water: air refills while the eyes are underwater. Default: `false`.
- `creraces:can_breathe_in_lava`: (Boolean) Breathes lava: air refills while the eyes are in lava. Default: `false`.
- `creraces:can_breathe_on_land`: (Boolean | Integer) Whether open air is breathable. Default: `true`.
  - `false`: Loses one point of air a tick out of the liquids it breathes, as fast as drowning.
  - `Integer (N)`: Loses one point every N ticks instead (e.g., `3` for a third of the speed).
  - Out of its liquid, a race keeps breathing while its body still stands in that liquid, or under the matching effect: water and rain or Water Breathing for water breathers, lava or Fire Resistance for lava breathers.
  - Air runs out into `minecraft:drown` damage. A liquid the race can't breathe drains it like water; lava never drains an air breather, as in vanilla.
  - A lava race: `can_breathe_in_lava: true` and `can_breathe_on_land: false`, usually with `unaffected_by_lava` and `lava_vision`.
- `creraces:burns_in_sunlight`: (Boolean | Integer) The player catches fire when exposed to direct sunlight. A race immune to `minecraft:on_fire` or `unaffected_by_lava` never does. Default: `false`.
  - `true`: Standard burn behavior — equivalent to `20`. The player catches fire and their helmet loses durability every 20 ticks.
  - `Integer (N)`: The player catches fire in sunlight and their equipped helmet takes damage every N ticks.
    - `0`: Catches fire in sunlight, but the helmet is immune to durability loss.
    - `10`: Damages the helmet every 10 ticks (twice as fast as vanilla undead).
    - `40`: Damages the helmet every 40 ticks (twice as slow as vanilla undead).
- `creraces:immune_to_damage`: (List) Damage source IDs that the player is completely immune to.
  - Example: `["minecraft:in_fire", "minecraft:on_fire", "minecraft:lava", "minecraft:in_wall"]`
- `creraces:negate_effects`: (List) Mob effect IDs that cannot be applied to the player.
  - Example: `["minecraft:poison", "minecraft:wither"]`

### Vision & Perception
- `creraces:water_vision`: (Boolean) Grants permanent Water Breathing vision (clearer water).
- `creraces:lava_vision`: (Boolean) Grants clearer vision while submerged in lava.

### Movement & Physics
- Flight is the `creraces:flight` trait (see [[Traits]]), with resource costs and conditions.
- `creraces:liquid_speed_multiplier`: ([[Scaling]]) Multiplier for the **base fluid movement constant** (Vanilla: `0.02f`). Effectively scales the acceleration and swimming speed of the player. Requires the player to be "submerged" without the `unaffected_by_water` flag. Default: `1.0`.
- `creraces:unaffected_by_water`: (Boolean) Completely bypasses all liquid physics (buoyancy, fluid pushing, swimming animations, and movement slowdown). Allows the player to walk and jump on the seabed as if it were dry land.
- `creraces:unaffected_by_lava`: (Boolean) Completely bypasses liquid physics for lava. Allows walking through it like air (requires direct damage/fire immunity to survive).
- `creraces:cannot_sprint`: (Boolean) Prevents the player from sprinting.

### Health & Regeneration
- `creraces:regeneration_multiplier`: ([[Scaling]]) Multiplies the health natural regeneration (from a full food bar) restores. `0` stops it, along with the hunger it costs. Default: `1.0`.

### Biological Toggles
- `creraces:is_undead`: (Boolean) Tags the player as undead.
  - Inherits vanilla undead behaviors (Smite vulnerability, inverted healing/harming, Poison/Regeneration immunity, ignored by the Wither, can't drown). See [[Races#special-identity-flags]] for how 1.21.1 does this.
- `creraces:is_aquatic`: (Boolean) Tags the player as aquatic.
  - Inherits vanilla aquatic behaviors (Impaling vulnerability, pufferfish don't puff up at them).
  - Primarily used as a condition for aquatic-only traits.
  - Interacts with environmental effects (e.g., Camouflage removes if dry).
- `creraces:is_spirit`: (Boolean) Tags the player as a spirit.
  - Enables interaction with **Torii Gate Bells** to toggle the Spirit Realm.
  - Allows learning spirit-restricted abilities from scrolls.
- `creraces:is_tiny`: (Boolean) Tags the player as a tiny race.
  - Allows learning tiny-restricted abilities from scrolls.
  - Fundamental tag for small-bodied races (e.g., Pixies).
 
### Combat & Vitality
- `creraces:immune_to_knockback`: (Boolean) Grants 100% knockback resistance.

### Food & Hunger
- `creraces:no_hunger`: (Boolean) Completely removes the hunger bar.
- `creraces:no_hunger_drain`: (Boolean) The hunger bar never decreases over time.
- `creraces:fixed_hunger`: ([[Scaling]]) Forces the hunger bar to a specific value. Default: `0.0`.
- `creraces:allowed_food_types`: (List) Explicitly allowed food groups or IDs.
  - Keywords: `meat`, `vegetable`, `fruit`, `grain`, `sweet`, `dairy`, `seafood` (native keywords), `#tag` (vanilla/mod tags), or `namespace:item_id`.
- `creraces:blocked_food_types`: (List) Forbidden food items.
- `creraces:can_eat_when_full`: (Boolean) Allows the player to consume food even if their hunger bar is full.

### Social & Interaction
- `creraces:hated_by_entities`: (List) Entity types that will attack the player on sight.
- `creraces:respected_by_entities`: (List) Entity types that will ignore the player (neutralize hostility).
- `creraces:defended_by_entities`: (List) Entity types that will protect the player if they are attacked.
- `creraces:can_command_socials`: (Boolean) Allows the player to use a Commanding Staff to direct "respected" mobs.

### Special Mechanics
- `creraces:spawn_on_death`: (Object) Configuration for spawning entities when the player dies.
  - `entity_type`: The ID of the entity to spawn.
  - `nbt`: NBT string for the spawned entity.
  - `count`: Number of entities to spawn.

---

## Technical IDs
When defining lists (e.g., `immune_to_damage`), the engine automatically standardizes IDs:
- `#tag_name` -> `#minecraft:tag_name`
- `item_id` -> `minecraft:item_id`
- **Native Keywords**: Standardized identifiers for common food groups (e.g., `seafood`, `meat`, `vegetable`). These are "virtual categories" that bundle vanilla and modded tags together. They are defined **without a hash** to distinguish them from real game tags. Includes support for Farmer's Delight and other common mod tags:
  - `meat`: All vanilla and modded items identified as meat.
  - `vegetable`: Common vegetable tags (`#forge:vegetables`, `#farmersdelight:vegetables`, `#forge:salad_ingredients`, etc.).
  - `fruit`: Common fruit tags (`#forge:fruits`, `#forge:berries`, etc.).
  - `grain`: Cereal and grain tags (`#forge:grain`, `#forge:grains`, `#forge:bread`, `#forge:pasta`, etc.).
  - `sweet`: Desserts and sweets (`#forge:sweets`, `#farmersdelight:desserts`, etc.).
  - `dairy`: Milk and dairy products (`#forge:dairy`, etc.).
  - `seafood` / `fishes`: All fish and seafood tags (`#minecraft:fishes`, `#forge:raw_fishes`, etc.).

---
*For triggered logic, see [[Traits]] and [[Abilities]].*
