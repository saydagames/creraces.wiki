# Actions

Actions are the "verbs" of the engine, they perform changes to the world, the player, or entities. They are primarily used inside [[Traits]] components like `on_tick` or `on_hurt`.

> [!NOTE]
> Actions follow the global [[Engine Formatting Standards|Home]] and all actions that use **(Scaling)** values support the `state:self` pattern. When used within an ability, `state:self` will resolve to that specific ability's persistent state variables.

---

## Generic Parameters
Every action supports these optional parameters:
- `chance`: ([[Scaling]]) Probability of execution (0.0 to 1.0). Default: `1.0`.

---

## Logic & Timing

- `creraces:delay`: Delays execution of child actions.
  - `ticks`: ([[Scaling]]) Amount of time to wait. Subject to `DELAY_ACTION_MAX_TICKS` config.
  - `actions`: (List) [[Actions]] to execute after the delay.
- `creraces:conditional`: Executes different actions based on a condition.
  - `condition`: ([[Conditions]]) The test to perform.
  - `if_true`: (List) [[Actions]] to execute if successful.
  - `if_false`: (List) [[Actions]] to execute if failed.
- `creraces:cancel`: Aborts the current action pipeline. If used in an ability, returning `false` suppresses resource costs and cooldowns.
- `creraces:set_cooldown`: Sets the cooldown for an ability or state.
  - `id` / `state`: (String) Ability or state ID (e.g., `creraces:smackdown`). Defaults namespace to `creraces:` if unqualified.
  - `value`: ([[Scaling]]) Duration in ticks. Default: `100`.
- `creraces:clear_cooldowns`: Instantly resets all of the player's ability cooldowns.
- `creraces:toggle_state`: Flips a state variable between two values and fires transition actions.
  - `state`: (String) State ID or `self`.
  - `on_value` / `off_value`: ([[Scaling]]) Values to flip between. Default: `1.0` / `0.0`.
  - `on_enable` / `on_disable`: (List) [[Actions]] executed on each respective transition.
- `creraces:bind`: Forcefully binds an ability to a slot.
  - `slot`: (String) `a1`, `a2`, `a3`, `a4`, `a5`.
  - `id`: (String) The ability ID to bind.
  - `save_to`: (String) Optional customization key to save the *previous* ability ID in.
- `creraces:unbind`: Clears an ability from a slot or restores a previously saved one.
  - `slot`: (String) `a1`, `a2`, `a3`, `a4`, `a5`.
  - `restore_from`: (String) Optional customization key to restore the ability ID from.
- `creraces:set_flag`: Sets a boolean identity flag on the player.
  - `flag`: (String) Flag to set: `isInSpiritRealm` / `is_in_spirit_realm` / `inSpiritRealm`, `isSmallBuild` / `is_small_build` / `minibuild`, `isSpirit` / `is_spirit` / `spirit`, `isTiny` / `is_tiny` / `tiny`.
  - `value`: (Boolean) Target state. Default: `false`.
- `creraces:channel`: Holds execution until a cast bar finishes, with optional interrupt and panic-cast paths. The action returns immediately after the channel starts; all result branches fire asynchronously.
  - `duration`: (Int) Channel time in ticks. Default: `60`.
  - `cancelable_by_damage`: (Boolean) Interrupts the channel when the player takes damage. Default: `false`.
  - `cancelable_by_movement`: (Boolean) Interrupts if the player moves more than 0.15 blocks from the start position. Default: `false`.
  - `panic_cast`: (Boolean) If `true`, re-activating the same ability mid-channel immediately completes it, drains mana to `0`, and fires `on_panic_complete`. Default: `false`.
  - `during_effects`: (List) Mob effects applied each tick while channeling. Format: `{ "id": "effect:id", "amplifier": 0, "duration": 30 }`. The `duration` field controls how long the effect persists after the channel ends; defaults to `30` ticks (1.5 s).
  - `during_actions`: (List) [[Actions]] executed each tick while channeling.
  - `on_complete`: (List) [[Actions]] executed when the channel finishes normally.
  - `on_panic_complete`: (List) [[Actions]] executed on a panic cast. Falls back to `on_complete` if absent.
  - `on_interrupt`: (List) [[Actions]] executed when the channel is cancelled by damage or movement.
  - `on_already_channeling`: (List) [[Actions]] executed when the ability is activated again while already channeling (and `panic_cast` is `false`).

---

## Visual & Audio

- `creraces:spawn_particles`: Spawns visual effects.
  - `particle`: (String) Particle ID.
  - `block`: (String) Block ID (e.g., `minecraft:dirt`). Required when `particle` is `minecraft:block` or `minecraft:falling_dust`.
  - `item`: (String) Item ID (e.g., `minecraft:diamond`). Required when `particle` is `minecraft:item`.
  - `color`: (Object) `r`, `g`, `b` floats in the range 0.0-1.0. Used when `particle` is `minecraft:entity_effect`. Default: white. Applies on 1.21.1 only, where the tint became a real particle argument; 1.20.1 ignores it.
  - `count`: ([[Scaling]]) Particles spawned at each location. Default: `1`.
  - `dx/dy/dz`: ([[Scaling]]) Velocity or spread/offset.
  - `spread`: ([[Scaling]]) Fallback for dx/dy/dz if not specified.
  - `speed`: ([[Scaling]])
  - `spin`: ([[Scaling]]) Global rotation speed.
  - `shape`: (String) Optional geometric layout: `circle`, `disc`, `sphere`, or `helix`.
  - `points`: ([[Scaling]]) Number of locations in the shape. Defaults to `count` value if omitted (in which case `count` is treated as `1`).
  - `radius`: ([[Scaling]]) (for shapes).
  - `axis`: (String) `X`, `Y`, or `Z`. Default: `Y` (for circle/disc).
  - `height` / `rotations`: ([[Scaling]]) (for helix).
  - `targets`: (List) Defaults to `["enemies", "self"]`. See [[Target-Filter]].
- `creraces:play_sound`: Audio playback at entity location.
  - `sound`: (String) Sound ID.
  - `volume` / `pitch`: ([[Scaling]]) Default: `1.0`.
  - `use_target`: (Boolean) If true, plays at target instead of player.
- `creraces:stop_sound`: Stops a specific sound.
  - `sound`: (String) Sound ID.
  - `source`: (String) Registry ID (e.g., `player`, `ambient`).
- `creraces:beam`: Visual line effect between player and targets.
  - `duration`: ([[Scaling]]) Ticks the beam stays active. Default: `0.0`.
  - `length`: ([[Scaling]]) Max distance. Subject to `BEAM_MAX_LENGTH` config. Default: `16.0`.
  - `radius`: ([[Scaling]]) Width of the beam. Subject to `AOE_MAX_RADIUS` config. Default: `0.25`.
  - `drain_rate`: ([[Scaling]]) Amount to subtract from resource per tick. Default: `0.0`.
  - `color`: (List) RGBA values as floats (e.g., `[1.0, 0.0, 0.0, 1.0]` for red). Default: `[1.0, 1.0, 1.0, 1.0]` (white).
  - `sync_interval`: (Int) Ticks between client syncs. Default: `2`.
  - `actions`: (List) Actions to perform on entities hit by the beam.
  - `targets`: Default: `["enemies"]`. See [[Target-Filter]].
- `creraces:tether`: Creates a persistent link to a target that runs actions on a timer and fires callbacks when it ends.
  - `duration`: ([[Scaling]]) Total ticks the tether lasts.
  - `max_distance`: ([[Scaling]]) Max length before the tether breaks.
  - `interval`: ([[Scaling]]) Ticks between each `actions` pulse.
  - `texture`: (String) Resource path for the visual line. Default: `minecraft:textures/entity/guardian_beam.png`.
  - `width`: ([[Scaling]]) Thickness of the visual line. Default: `0.1`.
  - `effects`: (Boolean) Whether to enable client-side visual effects on the tether line. Default: `true`.
  - `actions`: (List) [[Actions]] performed each `interval` while tethered.
  - `on_complete` / `on_fill`: (List) [[Actions]] when the tether expires normally.
  - `on_break`: (List) [[Actions]] when `max_distance` is exceeded.
  - `targets`: Default: `["enemies"]`. See [[Target-Filter]].
- `creraces:item_animation`: Triggers a visual item use animation.
  - `item`: (String) Registry ID of the item to animate.

---

## Combat & Movement

- `creraces:apply_effect`: Applies mob effects.
  - `effect`: (String) Mob effect ID. (Single effect mode)
  - `effects`: (List) List of objects containing `effect`, `duration`, and `amplifier`. (Plural effect mode)
  - `duration`: ([[Scaling]]) Ticks. Default: `200`.
  - `amplifier`: ([[Scaling]]) Default: `0`.
  - `ambient` / `visible`: (Boolean) Default: `true`.
  - `show_icon`: (Boolean) Whether the effect icon appears in the player's inventory HUD. Defaults to the same value as `visible`. Set to `true` while `visible` is `false` to hide particles but keep the icon visible.
  - `radius`: ([[Scaling]]) AoE radius.
  - `targets`: Default: `["enemies", "self"]` (if radius 0), else `["enemies"]`. See [[Target-Filter]].
  - `increment_amplifier`: (Boolean) If true, adds the new amplifier to the existing one.
- `creraces:remove_effect`: Removes mob effects.
  - `effect`: (String) Single effect ID to remove.
  - `effects`: (List) Multiple effects to remove in one call. Each entry is a string effect ID.
  - `radius`: ([[Scaling]]) AoE radius. Removes from all matching targets in range.
  - `targets`: Default: `["enemies", "self"]` (if radius 0), else `["enemies"]`. See [[Target-Filter]].
  - `use_target`: (Boolean) In single-target mode, removes from the active target instead of the player. Default: `false`.
- `creraces:attribute_modifier`: Manages attribute modifiers. See **[[Attributes#attribute-modifiers]]** for full parameter details.
- `creraces:dash`: Mobility boost.
  - `power`: ([[Scaling]]) Strength of the dash. Default: `1.0`.
  - `direction`: (String) `forward`, `backward`, `look`, `up`, `down`, `toward_target`, `away_from_target`. Default: `forward`. `toward_target` / `away_from_target` fall back to `forward` when no target is present.
  - `y_multiplier`: ([[Scaling]]) Multiplier for Y component in horizontal dashes. Default: `0.0`.
  - `y_boost`: ([[Scaling]]) Additive Y boost. Default: `0.0`.
  - `reset_fall`: (Boolean) Resets fall distance.
- `creraces:apply_velocity`: Forced movement.
  - `x` / `y` / `z`: ([[Scaling]]) Velocity components.
  - `mode`: (String) `push`, `pull`, `default`. Default: `default`.
  - `strength`: ([[Scaling]]) Intensity factor for `push`/`pull`.
  - `relative`: (Boolean) Applied as forward velocity relative to look direction.
  - `absolute`: (Boolean) Sets velocity instead of adding it.
  - `use_target`: (Boolean) Applies to target instead of player. Default: `true`.
- `creraces:damage`: Health modification.
  - `amount`: ([[Scaling]]) Default: `1.0`.
  - `damage_type`: (String) Registry ID (e.g., `minecraft:magic`). Default: `minecraft:player_attack`.
  - `knockback`: ([[Scaling]]) Intensity factor.
  - `source`: (String) Damage source entity: `self`, `target`. Default: `self`.
  - `fire_duration`: ([[Scaling]]) Seconds on fire.
  - `heal_amount`: ([[Scaling]]) Amount to heal the *player* when damage is dealt.
  - `stack_effect`: (String) Mob effect ID to check for bonus damage.
  - `damage_per_stack`: ([[Scaling]]) Extra damage per level of `stack_effect`.
  - `disable_knockback`: (Boolean) If true, prevents vanilla knockback.
  - `targets`: See [[Target-Filter]].
- `creraces:heal`: Restores health to the player or a target.
  - `amount`: ([[Scaling]])
  - `use_target`: (Boolean) If true and a target exists, heals the target instead of the player. Default: `false`.
  - `radius`: ([[Scaling]]) AoE radius. Heals all matching entities in range. Subject to `AOE_MAX_RADIUS` config.
  - `targets`: Target filter for AoE mode. Default: `["allies", "self"]`. See [[Target-Filter]].
- `creraces:launch_projectile`: Fires an entity from the player.
  - `projectile`: (String) Supported types: `minecraft:arrow`, `minecraft:spectral_arrow`, `minecraft:snowball`, `minecraft:egg`, `minecraft:ender_pearl`, `minecraft:fireball`, `minecraft:small_fireball`, `creraces:harpy_feather`, or `feather`. Any registered entity type that extends `Projectile` also works as a generic fallback.
  - `damage`: ([[Scaling]]) Base damage.
  - `speed`: ([[Scaling]])
  - `inaccuracy`: ([[Scaling]])
- `creraces:disable_shield`: Adds a shield cooldown to a target player.
  - `duration`: ([[Scaling]]) Ticks. Default: `60`.
- `creraces:set_on_fire`: Applies fire to the target or player.
  - `duration`: ([[Scaling]]) Seconds. Default: `5`.
- `creraces:recall_projectiles`: Recalls owned projectiles (e.g., feathers) back to the player.
  - `radius`: ([[Scaling]]) Search radius. Default: `64.0`.

---

## Items & Blocks

- `creraces:modify_value`: Resource and state modification.
  - `resource`: (String) `mana`, `energy`, `grit`, `rage`, `soul`, `karma`, `coins`, `food`, `saturation`, `health`, `air`, `ap`, `ad`, `ah`, `cr`, `passive_cd`, `custom:<key>`, `state:<key>`.
  - `value`: ([[Scaling]])
  - `operation`: (String) `set`, `add`, `multiply`. Default: `set`.
  - `mode`: (String) Coordinate capture mode for state resources: `STATIC`, `POS_X/Y/Z`, `BLOCK_X/Y/Z`, `TARGET_X/Y/Z`, `TARGET_BLOCK_X/Y/Z`. Default: `STATIC`.
  - `offset_x` / `offset_y` / `offset_z`: ([[Scaling]]) Coordinate offsets for capture modes. Default: `0.0`.
  - `persistent`: (Boolean) Marks the state value as persistent (survives logout). Default: `false`.
  - `show_bar`: (Boolean) Displays a HUD bar for `state:<key>` resources. Default: `false`.
  - `bar_max`: (Integer) Maximum value the bar represents. Required when `show_bar` is `true`.
  - `label`: (String) Text shown next to the bar. Defaults to the resource key path.
  - `bar_color`: (String) Hex color for the bar fill (e.g., `#FF4500`). Default: white (untinted).
  - `use_target`: (Boolean) Applies to target entity for non-state resources. Default: `false`.
  - `targets`: (List) Target filter applied when `use_target` is `true`. Default: `["enemies", "self"]`. See [[Target-Filter]].
  - `fail_if_insufficient`: (Boolean) Returns `false` if the result would be negative. Default: `false`.
- `creraces:give_item` / `creraces:drop_item` / `creraces:consume_item`: Item handling.
  - `item`: (String) Item ID.
  - `amount`: ([[Scaling]])
  - **Note**: `give_item` drops the item at the player's feet if their inventory is full.
- `creraces:steal_item`: Inventory theft from target player.
  - `chance`: ([[Scaling]]) Success rate. Default: `0.5`.
  - `slot`: (String) `mainhand`, `offhand`, `random`. Default: `random`.
- `creraces:smelt_item`: Instantly smelts item(s) in the player's main hand based on vanilla furnace recipes.
  - `amount`: (Integer) Number of items to smelt from the stack. Smelted results go to inventory if the stack is not fully consumed. Default: `1`.
- `creraces:place_block` / `creraces:break_blocks`: Block modification.
  - `block`: (String) Block ID to place (`place_block` only).
  - `radius`: ([[Scaling]]) `break_blocks` only. Area of effect. Subject to `BREAK_BLOCKS_MAX_RADIUS` config. Default: `1.0`.
  - `drop_items`: (Boolean) `break_blocks` only. Whether broken blocks drop as items. Default: `true`.
  - `math`: (String) Rounding mode for coordinates: `round`, `floor`, `ceil`. Default: `floor`.
  - `offset_x` / `offset_y` / `offset_z`: ([[Scaling]]) Position offset. Default: `0.0`.
  - `absolute`: (Boolean) Treat offsets as absolute world coordinates. Default: `false`.
  - `use_target` / `use_target_block`: (Boolean) Position source. Default: `false`.
  - `particle`: (String) `place_block` only. Particle ID to spawn. Supports **Particle ID** or **Block ID** (e.g., `minecraft:dirt`) to use that block's break particles.
  - `particle_count`: (Integer) `place_block` only. Number of particles. Default: `10`.
  - `sound`: (String) `place_block` only. Sound ID to play on placement.
  - `overwrite`: (Boolean) `place_block` only. If true, replaces existing blocks. Default: `false`.
  - `use_raycast`: (Boolean) `place_block` only. Place at the block face the player is looking at. Takes priority over `use_target` / `use_target_block`. Default: `false`.
  - `ray_range`: ([[Scaling]]) `place_block` only. Max raycast distance when `use_raycast` is true. Default: `10.0`.
  - `data`: (List) `place_block` only. List of NBT modifications:
    - `key`: (String) NBT key. Use `owner` (value `1`) to store the player's UUID.
    - `value`: ([[Scaling]]) Value to set. Stored as `Int` if whole, else `Double`.
    - `mode`: (String) `SET`, `ADD`, `REMOVE`, `MULTIPLY`, `SET_LEAST`, `SET_MOST`. Default: `SET`.
- `creraces:interact_block`: Simulates a right-click interaction on a block.
  - `offset_x/y/z`: ([[Scaling]]) Position offset.
  - `use_interact_pos`: (Boolean) Base offset on `interact_pos`. Default: `true`.
- `creraces:remove_block`: Removes a block at the specified location.
  - `x/y/z`: ([[Scaling]]) Relative offset.
  - `use_target`: (Boolean) Offset from target instead of player.
  - `use_target_block`: (Boolean) Offset from `interact_pos` (e.g., block right-click).
  - `absolute`: (Boolean) Treat x/y/z as absolute world coordinates. Default: `false`.
  - `use_raycast`: (Boolean) Remove the block the player is currently looking at instead of an offset position. Default: `false`.
  - `ray_range`: ([[Scaling]]) Max raycast distance when `use_raycast` is true. Default: `10.0`.
  - `math`: (String) Rounding mode for coordinates: `round`, `floor`, `ceil`. Default: `floor`.
  - `particle`: (String) Optional. Particle ID to spawn on removal.
  - `particle_count`: (Integer) Optional. Number of particles to spawn. Default: `10`.
  - `sound`: (String) Optional. Sound ID to play on removal.
  - `bypass`: (Boolean) If true, overrides the `REMOVE_BLOCK_HARDNESS_LIMIT` config restrictions and allows removing indestructible blocks (Bedrock). Default: `false`.
- `creraces:update_block`: Modifies an existing block's NBT data or blockstate properties in-place.
  - `absolute`: (Boolean) Whether offsets are absolute world coordinates. Default: `false`.
  - `offset_x/y/z`: ([[Scaling]]) Coordinate offsets.
  - `math`: (String) Rounding mode for coordinates: `round`, `floor`, `ceil`. Default: `floor`.
  - `load_chunk`: (Boolean) If true, ensures the chunk is loaded before updating. Default: `true`.
  - `data`: (List) Optional. List of NBT modifications (same as `place_block`. Supports `owner` key).
  - `state`: (Object) Optional. Key-value pairs of block state properties to update (e.g., `{ "lit": "true" }`).
- `creraces:enchant`: Modifies enchantments on an item. Supports dynamic enchantment IDs (e.g., `custom:<key>`).
  - `enchantment`: (String) Enchantment ID or customization variable.
  - `level`: ([[Scaling]]) Target enchantment level.
  - `slot`: (String) `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`, or inventory index (0-35). Default: `mainhand`.
  - `use_target`: (Boolean) Modify target's item instead. Default: `false`.
  - `mode`: (String) `ADD`, `SET`, `REMOVE`. Default: `SET`.
- `creraces:get_enchantment`: Captures enchantment details from an item and saves them to variables.
  - `enchantment`: (String) Optional. Specific enchantment ID to look for. If omitted, grabs the first enchantment found.
  - `save_id_to`: (String) Customization key to save the enchantment ID to.
  - `save_level_to`: (String) State key to save the enchantment level to (e.g., `state:self:level`).
  - `slot`: (String) `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`, or inventory index. Default: `mainhand`.
  - `use_target`: (Boolean) Capture from target instead. Default: `false`.
- `creraces:durability`: Adds to, sets, multiplies, or fully restores the remaining durability of a damageable item.
  - `modifier`: ([[Scaling]]) Amount applied to remaining durability. Default: `1.0`.
  - `operation`: (String) `ADD`, `SET`, `MULTIPLY`, `REMOVE`. Default: `ADD`.
  - `slot`: (String) `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`, or inventory index (0-35). Default: `mainhand`.
  - `use_target`: (Boolean) Modify target's item instead. Default: `false`.

---

## World & Dimension

- `creraces:summon_entity` / `creraces:mass_summon`: Entity spawning.
  - `entity`: (String) Entity type ID (`summon_entity` only).
  - `min_count` / `max_count`: ([[Scaling]]) `mass_summon` only. Count range to spawn. Default: `1` to `3`.
  - `range`: ([[Scaling]]) Random horizontal offset from spawn origin. Default: `0.0` (`summon_entity`), `6.0` (`mass_summon`).
  - `use_raycast`: (Boolean) Spawns at the block surface the player is looking at.
  - `ray_range`: ([[Scaling]]) Max raycast distance. Default: `10.0`.
  - `use_target`: (Boolean) Spawns at target entity position.
  - `offset_y`: ([[Scaling]]) Vertical adjustment.
  - `pool`: (List) Weighted list of objects: `{ "entity": "id", "weight": 10 }`.
  - `tame`: (Boolean) Tames the entity to the player (for `summon_entity`).
  - `mark_as_servant`: (Boolean) Persistent attribution to player. Default: `false`.
- `creraces:aoe`: Executes nested actions on nearby entities.
  - `radius`: ([[Scaling]]) Search radius. Subject to `AOE_MAX_RADIUS` config. Default: `5.0`.
  - `targets`: Default: `["enemies"]`. See [[Target-Filter]].
  - `required_effect` / `not_effect`: (String) Filter by mob effect.
  - `fail_if_empty`: (Boolean) If true, action returns `false` if no targets were hit.
  - `actions`: (List) [[Actions]] to execute on each target.
- `creraces:morph`: Transforms the player into an entity (requires Twilight Lib).
  - `entity_type`: (String) Entity ID. Leave empty/null to clear morph.
  - `scale`: ([[Scaling]]) Pehkui scale modifier. Default: `1.0`.
- `creraces:change_size`: Instantly applies a physical scale change.
  - `scale`: (Object) Scaling factors for `width` and `height`.
  - `use_target`: (Boolean) If true, applies to target instead of player.
- `creraces:teleport`: Warps the player to specific coordinates.
  - `x` / `y` / `z`: ([[Scaling]])
  - `dimension`: (String) Dimension ID (e.g., `minecraft:the_nether`).
  - `dimension_key`: (String) Customization key containing a dimension ID.
- `creraces:enter_spirit_realm`: Toggles ethereal state.
  - `radius`: ([[Scaling]]) If set, pulls nearby players into the realm with you.
- `creraces:enter_pocket` / `creraces:expand_pocket`: Racial pocket dimensions.
  - `dimension` / `structure`: (String) Structure or dimension ID.
  - `cost`: ([[Scaling]]) Resource cost.
  - `limit`: ([[Scaling]]) Max room expansions.
  - `faces`: (Mapping) Defines expansion structures per direction.
- `creraces:claim_territory`: Attempts to claim the island of chunks around the player as clan territory. Fires result-branch actions based on the outcome. Requires `creraces:enable_territory: true` in the race JSON.
  - `valid_biomes`: (List) Biome IDs, `#tag`s, or temperature comparisons (`temp>=X`, `temp<=X`, `temp>X`, `temp<X`). The chunk containing the placement position must meet the race's `territory_biome_threshold`; per-chunk expansion uses the same check. Empty = any biome.
  - `leader_only`: (Boolean) If true, only the faction leader can trigger a claim. Default: `false`.
  - `anchor_y_offset`: (Int) Y offset applied to the interact position when placing the root anchor block. Default: `-1` (one block below, matching the Dryad sapling pattern).
  - `spirit_realm_dimension`: (String) Dimension ID of the race's spirit realm. When the player is in this dimension, biome validity is checked against their stored node position in the overworld. Default: `"creraces:spirit_realm"`.
  - `spirit_node_x_state` / `spirit_node_y_state` / `spirit_node_z_state`: (String) Persistent-state keys used to store the overworld node coordinates (used only in the spirit realm dimension path). Defaults: `"creraces:node_x"`, `"creraces:node_y"`, `"creraces:node_z"`.
  - `on_success`: (List) [[Actions]] run when new chunks are claimed.
  - `on_not_leader`: (List) [[Actions]] run when `leader_only` is true and the player is not the faction leader. The action always returns `false` (no resource cost or cooldown).
  - `on_invalid_biome`: (List) [[Actions]] if the position does not meet the biome requirement.
  - `on_enemy_territory`: (List) [[Actions]] if the center chunk belongs to a different clan.
  - `on_inside_own`: (List) [[Actions]] if all chunks in the island are already owned by the same clan (no new territory added).
- `creraces:sleep`: Forcibly puts the player to sleep without a bed.
  - `set_spawn`: (Boolean) If true, updates the player's respawn point. Default: `false`.

---

## Utility & Meta

- `creraces:command`: Executes a server-side command.
  - `command`: (String) Supports `@s` (player UUID) and `@t` (target UUID).
  - `as_op`: (Boolean) Escalates permission ONLY if the player is already an operator.
  - `at_entity`: (Boolean) Runs command at the player's current location.
- `creraces:message`: Sends chat or hotbar notifications.
  - `text`: (String) Supports `&` color codes or translation keys.
  - `actionbar`: (Boolean) If true, shows above hotbar instead of in chat.
  - `value`: ([[Scaling]]) Optional. Evaluates a value to inject into the text using `%s` or `%d`.
- `creraces:open_gui`: Opens a container or special menu.
  - `gui`: (String) `inventory`, `crafting`, `enderchest`, `chest`, `barrel`, `anvil`, `furnace`, `smoker`, `blast_furnace`, `loom`, `cartography`, `grindstone`, `stonecutter`, `mirror`, `skill_wheel`, `race_selection`.
  - `radius`: ([[Scaling]]) Scan radius for block-based GUIs. Default: `4.0`.
- `creraces:modify_entity_data`: Modifies persistent NBT data on an entity.
  - `key`: (String) Data key. Subject to `ENTITY_DATA_KEY_MAX_LENGTH` config.
  - `value`: ([[Scaling]])
  - `operation`: `SET`, `ADD`, `REMOVE`, `MULTIPLY`.
  - `use_target`: (Boolean) If true, modifies target instead of player.
- `creraces:set_customization`: Modifies customization variables.
  - `key`: (String) Variable ID.
  - `value`: (String) Value to set.
  - `mode`: (String) Coordinate capture mode. `STATIC` stores the `value` field as-is. `POS_X/Y/Z` stores the player's exact coordinates (float). `BLOCK_X/Y/Z` stores integer block coordinates. `POS_DIM` stores the player's current dimension ID. `TARGET_X/Y/Z` stores the target entity's coordinates. `TARGET_BLOCK_X/Y/Z` stores the interacted block's coordinates. `TARGET_BLOCK_DIM` stores the interacted block's dimension ID. `REMOVE` deletes the key. Default: `STATIC`.
  - `offset_x` / `offset_y` / `offset_z`: ([[Scaling]]) Coordinate offsets for position modes.
- `creraces:toggle_minibuild`: Toggles the player's "small build" visual mode.
- `creraces:display_resource`: Forces a UI refresh of the player's primary resource. (Mainly internal).

---
*For logic control, see [[Conditions]].*

