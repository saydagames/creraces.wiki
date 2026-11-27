# Passives

Passives are root-level fields on a race. The `creraces:passives` [[Traits|trait]] grants any of them only while a condition holds.

> [!NOTE]
> All passives follow the global [[Engine Formatting Standards|Home]] and use the `creraces:` namespace.

---

## Behavioral Flags

### Breathing & Environmental
- `creraces:can_breathe_underwater`: (Boolean) Breathes water, only with the head underwater. Default: `false`.
- `creraces:can_breathe_in_water`: (Boolean) Breathes water, and also keeps breathing with the head out while standing in water or rain. Default: `false`.
- `creraces:can_breathe_in_lava`: (Boolean) Breathes lava: air refills while the eyes are in lava. Default: `false`.
- `creraces:can_breathe_on_land`: (Boolean | Integer) Whether open air is breathable. Default: `true`.
  - `false`: Loses one point of air a tick out of the liquids it breathes, as fast as drowning.
  - `Integer (N)`: Loses one point every N ticks instead (e.g., `3` for a third of the speed).
  - Out of its liquid, Water Breathing keeps a water breather going and Fire Resistance a lava breather. A lava breather also keeps breathing while its body is in lava.
  - For a race that breathes water but not air, a turtle helmet charges underwater and lasts 10 seconds on land.
  - Air runs out into `minecraft:drown` damage. A liquid the race can't breathe drains it like water. Lava never drains an air breather.
  - A lava race: `can_breathe_in_lava: true` and `can_breathe_on_land: false`, usually with `unaffected_by_lava` and `lava_vision`.
- `creraces:burns_in_sunlight`: (Boolean | Integer) The player catches fire when exposed to direct sunlight. A race immune to `minecraft:on_fire` or `unaffected_by_lava` never does. Default: `false`.
  - `true`: Standard burn behavior — equivalent to `20`. The player catches fire and their helmet loses durability every 20 ticks.
  - `Integer (N)`: The player catches fire in sunlight and their equipped helmet takes damage every N ticks.
    - `0`: Catches fire in sunlight, but the helmet is immune to durability loss.
- `creraces:immune_to_damage`: (List) Damage source IDs that the player is completely immune to.
  - Example: `["minecraft:in_fire", "minecraft:on_fire", "minecraft:lava", "minecraft:in_wall"]`
- `creraces:negate_effects`: (List) Mob effect IDs that cannot be applied to the player.
  - Example: `["minecraft:poison", "minecraft:wither"]`

### Vision & Perception
- `creraces:water_vision`: (Boolean) Grants permanent Water Breathing vision (clearer water).
- `creraces:lava_vision`: (Boolean) Grants clearer vision while submerged in lava.

### Movement & Physics
- Flight is the `creraces:flight` trait (see [[Traits]]), with resource costs and conditions.
- `creraces:liquid_speed_multiplier`: ([[Scaling]]) Multiplies swimming speed and acceleration. No effect with `unaffected_by_water`. Default: `1.0`.
- `creraces:unaffected_by_water`: (Boolean) Completely bypasses all liquid physics (buoyancy, fluid pushing, swimming animations, and movement slowdown). Allows the player to walk and jump on the seabed as if it were dry land.
- `creraces:unaffected_by_lava`: (Boolean) Completely bypasses liquid physics for lava. Allows walking through it like air (requires direct damage/fire immunity to survive).
- `creraces:cannot_sprint`: (Boolean) Prevents the player from sprinting.
- `creraces:bouncy`: (Number) Lands as if on a slime block, wherever they are: bounces back up and takes no fall damage, without being slowed. The number is the least fall in blocks that bounces, scaled with the player's height (`0.25` is a quarter block); a shorter fall lands normally, so bounces die down. Sneaking lands normally. Their bodies (`split_body`) bounce too. A `creraces:passives` grant replaces it, so a race can bounce only under a condition, such as with nothing on its feet. `-1` is off. Default: `-1`.

### Health & Regeneration
- `creraces:regeneration_multiplier`: ([[Scaling]]) Multiplies the health natural regeneration (from a full food bar) restores. `0` stops it, along with the hunger it costs. Default: `1.0`.

### Biological Toggles
- `creraces:is_undead`: (Boolean) Tags the player as undead.
  - Smite vulnerability, inverted healing/harming, Poison/Regeneration immunity, ignored by the Wither, can't drown.
- `creraces:is_aquatic`: (Boolean) Tags the player as aquatic.
  - Impaling vulnerability; pufferfish don't puff up at them.
  - Interacts with environmental effects (e.g., Camouflage removes if dry).
- `creraces:is_spirit`: (Boolean) Tags the player as a spirit.
  - Enables interaction with **Torii Gate Bells** to toggle the Spirit Realm.
  - Allows learning spirit-restricted abilities from scrolls.
- `creraces:is_tiny`: (Boolean) Tags the player as a tiny race: tiny-only abilities (`creraces:tiny` in an ability's `creraces:race`), the `creraces:race` condition and the `tiny` flag count them. A `creraces:passives` grant can make them tiny for a while, such as a Slime at its smallest.
  - Allows learning tiny-restricted abilities from scrolls.
 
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
- `creraces:respected_by_entities`: (List) Entity types that ignore the player: they never target, attack, ram or flee from them, even after being hurt by them. `#creraces:animals` lists vanilla's peaceful and neutral animals.
- `creraces:defended_by_entities`: (List) Entity types that will protect the player if they are attacked.
- `creraces:can_command_socials`: (Boolean) Allows the player to use a Commanding Staff to direct "respected" mobs.

### Special Mechanics
- `creraces:spawn_on_death`: (Object) Configuration for spawning entities when the player dies.
  - `entity_type`: The ID of the entity to spawn.
  - `nbt`: NBT string for the spawned entity.
  - `count`: Number of entities to spawn.

---

## Technical IDs
In lists such as `immune_to_damage`:
- `#tag_name` -> `#minecraft:tag_name`
- `item_id` -> `minecraft:item_id`
- **Food keywords** (no `#`) cover vanilla and common mod tags:
  - `meat`: All vanilla and modded items identified as meat.
  - `vegetable`: `#c:foods/vegetable`, plus Forge and Farmer's Delight vegetable tags.
  - `fruit`: `#c:foods/fruit`, `#c:foods/berry`, plus Forge and Farmer's Delight fruit and berry tags.
  - `grain`: `#c:foods/bread`, `#c:foods/pasta`, plus Forge and Farmer's Delight grain, bread and pasta tags.
  - `sweet`: `#c:foods/candy`, `#c:foods/cookie`, `#c:foods/chocolate`, plus Forge and Farmer's Delight dessert tags.
  - `dairy`: `#c:foods/milk`, `#c:foods/cheese`, plus Forge and Farmer's Delight milk and dairy tags.
  - `seafood` / `fishes`: `#minecraft:fishes`, `#c:foods/raw_fish`, `#c:foods/cooked_fish`, plus Forge and Farmer's Delight fish tags.
  - The `#c:foods/...` tags are the 1.21.1 names; on 1.20.1 the Forge tags apply.
