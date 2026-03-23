# Passives

Passives (or "Behavioral Flags") are hardcoded engine properties intrinsic to a race. Unlike [[Traits]], which are modular components, passives are defined as **root-level** properties within the race JSON and interact directly with vanilla Minecraft mechanics.

> [!NOTE]
> All passives follow the global [[Engine Formatting Standards|Home]] and use the `creraces:` namespace.

---

## Behavioral Flags

### Breathing & Environmental
- `creraces:can_breathe_underwater`: (Boolean) Player gains permanent water breathing and cannot drown. Default: `false`.
- `creraces:can_breathe_on_land`: (Boolean) If set to `false`, the player will start drowning when outside of water. Default: `true`.
- `creraces:burns_in_sunlight`: (Boolean) The player catches fire when exposed to direct sunlight. Default: `false`.
- `creraces:immune_to_damage`: (List) Damage source IDs that the player is completely immune to.
  - Example: `["minecraft:fire", "minecraft:lava", "minecraft:in_wall"]`
- `creraces:negate_effects`: (List) Mob effect IDs that cannot be applied to the player.
  - Example: `["minecraft:poison", "minecraft:wither"]`

### Vision & Perception
- `creraces:night_vision`: (Boolean) Grants permanent Night Vision.
- `creraces:water_vision`: (Boolean) Grants permanent Water Breathing vision (clearer water).
- `creraces:lava_vision`: (Boolean) Grants clearer vision while submerged in lava.

### Movement & Physics
- `creraces:can_fly`: (Boolean) Enables vanilla-style creative flight.
  - > [!TIP]
  - > For advanced flight with resource costs or "soggy wings" mechanics, use the modular `creraces:flight` trait instead.
- `creraces:liquid_speed_multiplier`: ([[Scaling]]) Multiplier for movement speed while in liquids. Default: `1.0`.
- `creraces:unaffected_by_water`: (Boolean) Removes the movement and mining speed penalties while underwater.
- `creraces:unaffected_by_lava`: (Boolean) Removes the movement penalty while in lava.
- `creraces:cannot_sprint`: (Boolean) Prevents the player from sprinting.

### Health & Regeneration
- `creraces:no_natural_regeneration`: (Boolean) Disables vanilla health regeneration from food/saturation.
- `creraces:regeneration_multiplier`: ([[Scaling]]) Multiplier for all health regeneration. Default: `1.0`.

### Combat & Vitality
- `creraces:immune_to_knockback`: (Boolean) Grants 100% knockback resistance.
- `creraces:invulnerability_ticks_multiplier`: ([[Scaling]]) Multiplier for "i-frames" after taking damage. Default: `1.0`.

### Food & Hunger
- `creraces:no_hunger`: (Boolean) Completely removes the hunger bar.
- `creraces:no_hunger_drain`: (Boolean) The hunger bar never decreases over time.
- `creraces:fixed_hunger`: ([[Scaling]]) Forces the hunger bar to a specific value. Default: `0.0`.
- `creraces:allowed_food_types`: (List) Explicitly allowed food groups or IDs.
  - Keywords: `meat` (all meats), `#tag` (item tags), or `namespace:item_id`.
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
- `meat` is a reserved keyword for all vanilla meat items.
