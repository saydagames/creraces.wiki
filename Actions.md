# Actions

Actions are the "verbs" of the engine—they perform changes to the world, the player, or entities. They are primarily used inside [[Traits]] components like `on_tick` or `on_hurt`.

> [!NOTE]
> Actions follow the global [[Engine Formatting Standards|Home]].

---

## Generic Parameters
Every action supports these optional parameters:
- `chance`: ([[Scaling]]) Probability of execution (0.0 to 1.0). Default: `1.0`.

---

## Logic & Timing

- `creraces:delay`: Delays execution of child actions.
  - `ticks`: ([[Scaling]]) Amount of time to wait.
  - `actions`: (List) [[Actions]] to execute after the delay.
- `creraces:conditional`: Executes different actions based on a condition.
  - `condition`: ([[Conditions]]) The test to perform.
  - `if_true`: (List) [[Actions]] to execute if successful.
  - `if_false`: (List) [[Actions]] to execute if failed.
- `creraces:cancel`: Aborts the current action pipeline. Useful inside a `creraces:conditional` to stop further effects.
- `creraces:toggle_state` / `creraces:set_state`: Modifies persistent variable states (often used for abilities).
  - `state`: (String) State ID or `slot`.
  - `value`: ([[Scaling]]) Target value.
  - `operation`: (String) `set`, `add`. Default: `set`.
  - `on_value` / `off_value`: (Scaling) Used by `toggle_state` to determine which value to flip to.
- `creraces:bind`: Forcefully binds an ability to a slot.
  - `slot`: (String) `a1`, `a2`, `a3`, `a4`, `a5`.
  - `ability`: (String) The ability ID to bind.
  - `save_to`: (String) Optional customization key to save the *previous* ability ID in.
- `creraces:unbind`: Clears an ability from a slot or restores a previously saved one.
  - `slot`: (String) `a1`, `a2`, `a3`, `a4`, `a5`.
  - `restore_from`: (String) Optional customization key to restore the ability ID from.

---

## Visual & Audio

- `creraces:spawn_particles`: Spawns visual effects.
  - `particle`: (String) Particle ID.
  - `count`: ([[Scaling]])
  - `dx/dy/dz`: ([[Scaling]]) Velocity or offset depending on particle.
  - `spread`: ([[Scaling]]) Fallback for dx/dy/dz if not specified.
  - `speed`: ([[Scaling]])
  - `targets`: (List) Defaults to `["enemies", "self"]`. See [[Target-Filter]].
- `creraces:play_sound` / `creraces:stop_sound`: Audio effects.
  - `sound`: (String) Sound ID.
  - `source`: (String) `master`, `music`, `record`, `weather`, `block`, `hostile`, `neutral`, `player`, `ambient`, `voice`.
  - `volume`: ([[Scaling]]) Default: `1.0`.
  - `pitch`: ([[Scaling]]) Default: `1.0`.
- `creraces:beam`: Visual line effect between player and targets.
  - `duration`: ([[Scaling]]) Ticks.
  - `radius`: ([[Scaling]]) Width of the beam.
  - `drain`: ([[Scaling]]) Amount to subtract from `resource` per tick.
  - `resource`: (String) `mana`, `energy`, etc.
  - `color`: (String) Hex color (e.g., `#FF0000`).
  - `actions`: (List) Actions to perform on entities hit by the beam.
- `creraces:tether`: Creates a persistent visual link.
  - `duration`: ([[Scaling]]) Ticks.
  - `distance`: ([[Scaling]]) Max length before breaking.
  - `interval`: (Int) Ticks between `interval_actions`.
  - `interval_actions`: (List) Actions performed while tethered.
  - `break_actions` / `complete_actions`: (List) Triggered when tether ends.
- `creraces:item_animation`: Triggers a visual item use animation.
  - `hand`: (String) `mainhand`, `offhand`.

---

## Combat & Movement

- `creraces:apply_effect` / `creraces:remove_effect`: Mob effects.
  - `effect`: (String) Mob effect ID. (Single effect mode)
  - `effects`: (List) List of objects containing `effect`, `duration`, and `amplifier`. (Plural effect mode)
  - `duration`: ([[Scaling]]) Ticks.
  - `amplifier`: ([[Scaling]])
  - `ambient` / `visible`: (Boolean)
  - `radius`: ([[Scaling]]) AoE radius.
  - `targets`: See [[Target-Filter]].
  - `increment_amplifier`: (Boolean) If true, adds the new amplifier to the existing one.
- `creraces:dash`: Mobility boost.
  - `power`: ([[Scaling]]) Strength of the dash.
  - `direction`: (String) `forward`, `backward`, `look`, `up`, `down`.
  - `y_multiplier`: ([[Scaling]]) Multiplier for Y component.
  - `y_boost`: ([[Scaling]]) Additive Y boost.
  - `reset_fall`: (Boolean) Resets fall distance.
- `creraces:apply_velocity`: Forced movement.
  - `x` / `y` / `z`: ([[Scaling]]) Velocity components.
  - `mode`: (String) `push`, `pull`, `default`.
  - `strength`: ([[Scaling]]) Intensity factor for `push`/`pull`.
  - `relative`: (Boolean) Applied as forward velocity relative to look direction.
  - `absolute`: (Boolean) Sets velocity instead of adding it.
  - `use_target`: (Boolean) Applies to target instead of player.
- `creraces:damage` / `creraces:heal`: Health modification.
  - `amount`: ([[Scaling]])
  - `damage_type`: (String) `minecraft:magic`, `minecraft:fireworks`, etc.
  - `targets`: See [[Target-Filter]].
- `creraces:launch_projectile`: Fires an entity.
  - `projectile`: (String) Entity ID.
  - `damage`: ([[Scaling]])
  - `speed`: ([[Scaling]])
  - `inaccuracy`: ([[Scaling]])
- `creraces:disable_shield`: Disables a player's shield.
  - `duration`: ([[Scaling]])
- `creraces:set_on_fire`: Applies fire.
  - `duration`: ([[Scaling]]) Seconds.

---

## Items & Blocks

- `creraces:modify_resource`: Resource modification.
  - `resource`: (String) `mana`, `energy`, `grit`, `rage`, `soul`, `karma`, `stacks`, `coins`, `health`, `food`, `air`, `custom:<key>`.
  - `value`: ([[Scaling]])
  - `operation`: (String) `add`, `set`.
- `creraces:give_item` / `creraces:drop_item` / `creraces:consume_item`: Item handling.
  - `item`: (String) Item ID.
  - `amount`: ([[Scaling]])
- `creraces:steal_item`: Inventory theft.
  - `chance`: ([[Scaling]]) Success rate.
  - `slot`: (String) `mainhand`, `offhand`, `random`.
- `creraces:smelt_item`: Instantly smelts main hand item.
- `creraces:place_block` / `creraces:break_blocks`: Block modification.
  - `block`: (String) ID.
  - `radius`: ([[Scaling]]) (For break)
  - `offset_x/y/z`: (Scaling)
  - `overwrite`: (Boolean) (For place)
- `creraces:remove_block`: Silent block removal.
  - `x/y/z`: ([[Scaling]]) Relative offset.
  - `use_target`: (Boolean) Offset from target instead of player.
  - `use_target_block`: (Boolean) Offset from interact_pos.

---

## World & Dimension

- `creraces:summon_entity` / `creraces:mass_summon`: Entity spawning.
  - `entity`: (String) ID.
  - `count` / `min_count` / `max_count`: ([[Scaling]])
  - `range`: ([[Scaling]]) Max horizontal randomization radius.
  - `use_raycast`: (Boolean) Places entity at block surface player is looking at.
  - `ray_range`: ([[Scaling]]) Max distance for raycast.
  - `use_target`: (Boolean) Spawns at target entity position if not raycasting.
  - `offset_y`: ([[Scaling]]) Additional vertical offset.
  - `pool`: (List) Weighted list of entities for `mass_summon`.
  - `tame`: (Boolean) Tames the entity to the player.
- `creraces:enter_pocket` / `creraces:expand_pocket`: Racial pocket dimensions.
  - `dimension` / `structure`: (ResourceLocation)
  - `cost`: ([[Scaling]])
  - `limit`: ([[Scaling]])
  - `faces`: (Mapping) Defines expansion structures per direction.
- `creraces:enter_spirit_realm`: Toggles ethereal state.
  - `radius`: ([[Scaling]]) If set, pulls nearby entities too.
- `creraces:sleep`: Forcibly puts the player to sleep.
  - `set_spawn`: (Boolean) Update respawn point.

---

## Utility & Meta

- `creraces:command`: Command execution.
  - `command`: (String) Supports `@s` (self) and `@t` (target).
  - `as_op`: (Boolean) Runs with op bypass.
  - `at_entity`: (Boolean) Runs at location.
- `creraces:message`: Chat/Hotbar messages.
  - `text`: (String) Supports `&` color codes.
  - `actionbar`: (Boolean) Show above hotbar instead of chat.
- `creraces:open_gui`: Opens a container or menu.
  - `gui`: (String) `crafting`, `enderchest`, `inventory`, `race_selection`, `skill_wheel`, `team_menu`, `mirror`.
  - `radius`: (Scaling) For block-based UIs.
- `creraces:modify_entity_data` / `creraces:set_customization`: NBT or customization modification.
  - `key`: (String) NBT or Customization key.
  - `value`: (Scaling or String) Value to set.
  - `operation`: `SET`, `ADD`, `REMOVE`, `MULTIPLY`.

---
*For logic control, see [[Conditions]].*

