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
- `creraces:burns_in_sunlight`: (Boolean | Integer) The player catches fire when exposed to direct sunlight. A race immune to `minecraft:on_fire` or `unaffected_by_lava` never does, and an umbrella held in either hand shades the player. Default: `false`.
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
- `creraces:conduit_power_on_land`: (Boolean) Conduit Power brightens the player's view on land as it does under water.
- `creraces:shaking`: (Boolean) The player's model shakes, as a freezing creature's does.
- `creraces:fov_multiplier`: ([[Scaling]]) Multiplies how far the player's field of view zooms from speed and effects. `0.5` halves the zoom. Default: `1.0`.
- `creraces:hidden_render_layers`: (List) Parts of the player's model nobody sees: `armor`, `elytra`, `held_item`, `cape`, `head` (worn blocks and skulls), `stuck_arrows`, `stuck_stingers`, `shoulder_parrot`, `trident_riptide`, `deadmau5`.

### Movement & Physics
- Flight is the `creraces:flight` trait (see [[Traits]]), with resource costs and conditions.
- `creraces:air_speed_multiplier`: ([[Scaling]]) Multiplies how fast the player moves in the air when not flying, e.g. `{ "scales_with": "minecraft:generic.movement_speed", "factor": 10 }` so speed effects work in the air too. Default: `1.0`.
- `creraces:liquid_speed_multiplier`: ([[Scaling]]) Multiplies swimming speed and acceleration. No effect with `unaffected_by_water`. Default: `1.0`.
- `creraces:unaffected_by_water`: (Boolean) Completely bypasses all liquid physics (buoyancy, fluid pushing, swimming animations, and movement slowdown). Allows the player to walk and jump on the seabed as if it were dry land.
- `creraces:unaffected_by_lava`: (Boolean) Completely bypasses liquid physics for lava. Allows walking through it like air (requires direct damage/fire immunity to survive).
- `creraces:cannot_sprint`: (Boolean) Prevents the player from sprinting.
- `creraces:cannot_glide`: (Boolean) The player can't glide with an elytra, and stops if they already are.
- `creraces:grounded`: (Boolean) The player counts as standing on something even in the air, so they can jump from mid-air.
- `creraces:swimming`: (Boolean) Sprinting puts the player in the swimming pose anywhere, not only in water.
- `creraces:pose`: (String) Holds the player in a pose, such as `standing`, `crouching`, `swimming`, `sleeping`, `fall_flying` or `spin_attack`. A grant replaces the race's pose.
- `creraces:movement_multiplier`: ([[Scaling]]) Multiplies the player's own movement each tick. It doesn't change pushes, pistons or knockback. Use one value for every axis, or `{ "x": ..., "y": ..., "z": ... }`, where a missing axis stays `1`. Default: `1.0`.
- `creraces:phasing`: (Object) Walks through blocks. Blocks the player passes through don't act on them (no cobweb slowdown, berry bush pricks or fire) and don't suffocate them, and their texture isn't drawn over the screen. A grant replaces the race's phasing.
  - `blocks`: (List) Block IDs or `#tags`.
  - `blacklist`: (Boolean) Passes through every block except `blocks`. Default: `false`.
  - `phase_down`: (Condition) While it holds, the player sinks through what they stand on. Default: sneaking.
  - `view_distance`: (Number) Inside a block, the view closes in to this many blocks of black fog. `0` leaves the view alone. Default: `0`.
- `creraces:walk_on_fluids`: (List) Fluid IDs or `#tags` whose surface the player stands on, as a strider does on lava. Only still fluid holds them up.
- `creraces:climbing`: (Object, or `true`) The player climbs as on a ladder while `condition` holds. A grant replaces the race's climbing.
  - `condition`: (Condition) Checked every tick, e.g. `creraces:horizontal_collision` to climb walls. Default: always.
  - `hold`: (Boolean) Whether the player can hold on without sliding down. Default: `true`.
  - `hold_condition`: (Condition) While it holds, the player holds on. Default: sneaking.
- `creraces:falling`: (Object) Changes falls while `condition` holds (checked every tick). A grant replaces the race's falling.
  - `gravity`: ([[Scaling]]) Speed lost to gravity each tick while falling. Vanilla is `0.08`; Slow Falling `0.01`. Default: unchanged.
  - `fall_damage`: (Boolean) `false` keeps the fall from hurting. Default: `true`.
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
- `creraces:is_mini`: (Boolean) Tags the player as a mini race (1:4): mini-only abilities (`creraces:mini` in an ability's `creraces:race`), the `creraces:race` condition and the `mini` flag count them. A `creraces:passives` grant can make them mini for a while, such as a Slime at its smallest, and so does a Shrinking or Enlargement potion that leaves them at Mini size.
  - Allows learning mini-restricted abilities from scrolls.
  - May use and build mini builds without the `mini_build` ability (see `MINI_BUILD_REQUIRES_LEARNED`).
  - Can ride other players by right-clicking their head or a shoulder; sneak to get off. A carrier at least normal height has all three seats, one over half height only the head. Attacking or raising a shield throws off the rider on that arm's shoulder.
- `creraces:is_large`: (Boolean) Tags the player as a large race (2:1), as `creraces:is_mini` does for mini: `creraces:large` in an ability's `creraces:race`, the `large` flag, grants and an Enlargement or Shrinking potion that leaves them at Large size.
  - May use and build large blocks without the `large_build` ability (see `LARGE_BUILD_REQUIRES_LEARNED`).
 
### Combat & Vitality
- `creraces:immune_to_knockback`: (Boolean) Grants 100% knockback resistance.

### Armor
- `creraces:blocked_armor`: (List) Item IDs or `#tags` the player can't wear.
- `creraces:max_armor`: (Object) `head`, `chest`, `legs`, `feet`: the most armor points one piece may give in that slot. A slot left out has no cap; pieces that give no armor, like an elytra, always fit.
- The armor slots, right-click equipping and dispensers refuse such armor, and armor already worn moves to the inventory (or drops when it's full). Separate from Twilight Lib's `allow_<slot>` attributes. A grant adds to `blocked_armor` and keeps the lower cap of each slot.

### Food & Hunger
- `creraces:no_hunger`: (Boolean) Completely removes the hunger bar.
- `creraces:no_hunger_drain`: (Boolean) The hunger bar never decreases over time.
- `creraces:fixed_hunger`: ([[Scaling]]) Forces the hunger bar to a specific value. Default: `0.0`.
- `creraces:allowed_food_types`: (List) Explicitly allowed food groups or IDs.
  - Keywords: `meat`, `vegetable`, `fruit`, `grain`, `sweet`, `dairy`, `seafood` (native keywords), `#tag` (vanilla/mod tags), or `namespace:item_id`.
- `creraces:blocked_food_types`: (List) Forbidden food items.
- `creraces:can_eat_when_full`: (Boolean) Allows the player to consume food even if their hunger bar is full.
- `creraces:exhaustion_multiplier`: ([[Scaling]]) Multiplies the exhaustion actions cost (sprinting, jumping, mining, healing). The `exhaustion` resource isn't scaled. Default: `1.0`.

### Social & Interaction
- `creraces:hated_by_entities`: (List) Entity types that will attack the player on sight.
- `creraces:respected_by_entities`: (List) Entity types that ignore the player: they never target, attack, ram or flee from them, even after being hurt by them. `#creraces:animals` lists vanilla's peaceful and neutral animals.
- `creraces:defended_by_entities`: (List) Entity types that will protect the player if they are attacked.
- `creraces:can_command_socials`: (Boolean) Allows the player to use a Commanding Staff to direct "respected" mobs.
- `creraces:can_control_turrets`: (Boolean) Allows the player to unpack Turret Crates and to load, upgrade and pack up their own turrets.
- `creraces:can_tinker`: (Boolean) Allows the player to work a Tinkerer's Workshop, which takes crafted items apart into the ingredients of the crafting-table recipe that makes them, using up one use of an Arcane and a Void Essence Bottle each time. Worn items give back fewer parts. Special recipes, recipes whose ingredients leave something behind or take the item they make (or another of its kind, as recolouring wool does) and items carrying anything beyond damage, enchantments and a name are never taken apart.

### Special Mechanics
- `creraces:experience_multiplier`: ([[Scaling]]) Multiplies the experience the player collects. Default: `1.0`.
- `creraces:blocked_game_events`: (List) Game event IDs or `#tags` the player sets off no vibrations for, e.g. `["minecraft:step"]` for silent steps.
- `creraces:unselectable_blocks`: (List) Block IDs or `#tags` the player's crosshair passes through, so they can reach what is behind, e.g. cobwebs.
- `creraces:keep_inventory`: (Boolean) Keeps items and experience on death, as the `keepInventory` gamerule does, for this player only. Whether it applies is settled as they die.
- `creraces:insomnia_multiplier`: ([[Scaling]]) Multiplies how long the player counts as having gone without sleep when phantoms decide whether to spawn: `0` keeps them away, `2` brings them twice as soon. Default: `1.0`.
- `creraces:allowed_effects`: (List) The only effect IDs the player can get; every other effect is refused, potions included. Empty (the default) allows all. A grant adds to the list.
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
