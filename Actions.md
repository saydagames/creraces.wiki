# Actions

Actions change the world, the player or other entities. They run from [[Abilities]], [[Traits]] and [[Globals]].

> [!NOTE]
> Actions follow the global [[Engine Formatting Standards|Home]]. In an ability, `state:self` is that ability's own state.

---

## Generic Parameters
Every action supports these optional parameters:
- `chance`: ([[Scaling]]) Probability of execution (0.0 to 1.0). Default: `1.0`.

## Choosing the Entity
Actions that work on an entity take `entity`: `self` (the caster) or `target`. The default depends on the action:
- **Target, else self** (`apply_effect`, `remove_effect`, `heal`, `apply_velocity`, `change_size`, `modify_entity_data`, `durability`, `enchant`, and where `spawn_particles` / `play_sound` happen): inside `aoe`, `on_hit` and the like this is the target, in a plain ability it is the caster.
- **Target only** (`damage`, `set_on_fire`, `disable_shield`, `steal_item`, `remove_entity`): these never fall back to the caster. Use `"entity": "self"` to hurt yourself on purpose.
- **Self** (`modify_value`, `set_flag`, `set_customization`, `give_item`, `message`, `teleport`, `attribute_modifier`, `remove_modifier`): the caster's own data. `"entity": "target"` works when the target is a player.

With `"entity": "target"` and no target, the action does nothing.

## Positions
Actions that work at a place take a `position` object, see [[Positions]]. An action whose position can't be found (no target, nothing in sight) fails, so the rest of an ability's actions don't run.

---

## Logic & Timing

- `creraces:delay`: Delays execution of child actions. The event that triggered them (see `event:` in [[Scaling]]) is kept for them. If the player dies before the delay is up, the actions don't run, unless the delay was started by their death (`on_death`).
  - `duration`: ([[Scaling]]) Ticks to wait. Subject to `DELAY_ACTION_MAX_TICKS` config. Default: `20`.
  - `actions`: (List) [[Actions]] to execute after the delay.
- `creraces:conditional`: Executes different actions based on a condition.
  - `condition`: ([[Conditions]]) The test to perform.
  - `if_true`: (List) [[Actions]] to execute if successful.
  - `if_false`: (List) [[Actions]] to execute if failed.
  - An empty or missing branch succeeds, so an ability still pays its cost and cooldown; end the branch with `cancel` to stop that, or check the requirement in `creraces:condition`.
- `creraces:cancel`: Aborts the current action pipeline. If used in an ability, returning `false` suppresses resource costs and cooldowns.
- `creraces:template`: Runs an action template with arguments. See [[Templates]].
  - `template`: (String) Template ID, e.g. `creraces:territory/claim_node`.
  - `args`: (Object) Values for the template's `$(name)` placeholders.
- `creraces:clear_cooldowns`: Instantly resets all of the player's ability cooldowns.
- `creraces:toggle_state`: Flips a state variable between two values and fires transition actions.
  - `state`: (String) State ID or `self`.
  - `on_value` / `off_value`: ([[Scaling]]) Values to flip between. Default: `1.0` / `0.0`.
  - `on_enable` / `on_disable`: (List) [[Actions]] executed on each respective transition.
- `creraces:bind`: Binds an ability to a slot.
  - `slot`: (String) `a1`, `a2`, `a3`, `a4`, `a5`.
  - `ability`: (String) The ability ID to bind.
  - `save_to`: (String) Optional customization key to save the *previous* ability ID in.
- `creraces:unbind`: Clears an ability from a slot or restores a previously saved one.
  - `slot`: (String) `a1`, `a2`, `a3`, `a4`, `a5`.
  - `restore_from`: (String) Optional customization key to restore the ability ID from.
- `creraces:set_flag`: Sets a flag on the caster, or with `"entity": "target"` on the target. Mobs carry flags as `creraces:<flag>` tags, which the spirit realm reads for `spirit` and `in_spirit_realm`.
  - `flag`: (String) `in_spirit_realm`, `mini_build`, `spirit`, `tiny`.
  - `value`: (Boolean) Default: `true`.
  - `operation`: (String) `set` or `toggle`. Default: `set`.
  - `mini_build` stays off in the dimensions listed in `MINI_BUILD_DIMENSION_BLACKLIST`. Setting `in_spirit_realm` records the player's position as the return point when it turns on.
- `creraces:channel`: Holds a cast bar, with interrupt and panic-cast paths. The action returns as soon as the channel starts; its branches run later, with the event that started it.
  - `duration`: ([[Scaling]]) Channel time in ticks. Default: `60`.
  - `cancelable_by_damage`: (Boolean) Taking damage interrupts it. Default: `false`.
  - `cancelable_by_movement`: (Boolean) Moving more than 0.15 blocks in a tick interrupts it. Default: `false`.
  - `panic_cast`: (Boolean) Using the ability again mid-channel finishes it at once with `on_panic_complete`. Charge for that in the branch itself (e.g. `modify_value`). Default: `false`.
  - `actions`: (List) [[Actions]] run every `interval` ticks while channeling, e.g. a short `apply_effect`.
  - `interval`: ([[Scaling]]) Ticks between `actions` runs. Default: `1`.
  - `on_complete`: (List) [[Actions]] when the channel finishes.
  - `on_panic_complete`: (List) [[Actions]] on a panic cast. Falls back to `on_complete`.
  - `on_interrupt`: (List) [[Actions]] when damage or movement cancels it.
  - `on_already_channeling`: (List) [[Actions]] when the ability is used again without `panic_cast`.

---

## Areas & Aiming

- `creraces:aoe`: The engine's area action. Runs `actions` once per entity found, with that entity as the target. Each entity's actions run on their own, so one failing does not stop the rest.
  - `position`: ([[Positions]]) Center. Default: the caster's feet.
  - `radius`: ([[Scaling]]) Subject to `AOE_MAX_RADIUS` config. Default: `5.0`.
  - `shape`: (String) `sphere` or `cube`, or their flat versions `circle` and `square`, which measure only across the ground. Round shapes measure to the closest point of each hitbox. Default: `sphere`.
  - `height`: ([[Scaling]]) How tall `circle` and `square` reach, centered on `position`. Default: `2` (one block up and down).
  - `targets`: Default: `["enemies"]`. See [[Target-Filter]].
  - `condition`: ([[Conditions]]) Checked with each candidate as the target, e.g. `has_effect`.
  - `max_targets`: ([[Scaling]]) Optional cap.
  - `sort`: (String) `nearest` or `random`; decides which entities `max_targets` keeps. Default: `nearest`.
  - `fail_if_empty`: (Boolean) Finding nobody fails the action. Default: `false`.
  - `actions`: (List) [[Actions]] run on each entity.
- `creraces:raycast`: Runs `actions` on the first entity under the caster's crosshair. Blocks stop the ray.
  - `range`: ([[Scaling]]) Default: `10.0`.
  - `targets`: Default: `["enemies"]`. See [[Target-Filter]].
  - `condition`: ([[Conditions]]) Checked with each candidate as the target.
  - `fail_if_empty`: (Boolean) Hitting nothing fails the action. Default: `false`.
  - `actions`: (List) [[Actions]] run on the entity hit.
- `creraces:beam`: A beam from the caster's eyes along their view that runs `actions` on every entity it touches. Fired once, it flashes briefly; held, it follows the caster's view.
  - `range`: ([[Scaling]]) Length. Subject to `BEAM_MAX_LENGTH` config. Default: `16.0`.
  - `radius`: ([[Scaling]]) How far from the beam's line a hitbox can be and still be hit; the beam is drawn this thick. Subject to `AOE_MAX_RADIUS` config. Default: `0.25`.
  - `yaw` / `pitch`: ([[Scaling]]) Degrees the beam turns right (negative: left) / up from the caster's view. Default: `0`.
  - `pierce_blocks`: (Boolean) Whether the beam goes through blocks; otherwise it ends at the first solid one. Default: `false`.
  - `duration`: ([[Scaling]]) Ticks the beam stays up; with a duration or drain it becomes a held ability, which only an ability in a slot can be (anywhere else it fires once). Default: `0.0`.
  - `drain_rate`: ([[Scaling]]) Resource drained per tick; a held beam with only a drain lasts until the resource runs out. Default: `0.0`.
  - `color`: (String) `#RRGGBB` or `#AARRGGBB`. Default: white.
  - `targets`: Default: `["enemies"]`. See [[Target-Filter]].
  - `condition`: ([[Conditions]]) Checked with each candidate as the target.
  - `actions`: (List) [[Actions]] run on each entity hit.
- `creraces:tether`: Links the caster to the target, running actions on a timer. Put it in an `aoe` or `raycast` to choose whom to tether.
  - `duration`: ([[Scaling]]) Total ticks. Default: `100`.
  - `range`: ([[Scaling]]) Distance at which the tether breaks. Default: `10.0`.
  - `interval`: ([[Scaling]]) Ticks between `actions` pulses. Default: `20`.
  - `texture`: (String) Line texture. Default: `minecraft:textures/entity/guardian_beam.png`.
  - `width`: ([[Scaling]]) Line thickness. Default: `0.1`.
  - `effects`: (Boolean) Client-side line effects. Default: `true`.
  - `actions` / `on_complete` / `on_break`: (List) [[Actions]] each pulse, when it expires, and when it breaks.

---

## Visual & Audio

- `creraces:spawn_particles`: Spawns particles at `position`.
  - `particle`: (String) Particle ID.
  - `position`: ([[Positions]]) Default: a block above the target, or the caster when there is no target.
  - `block`: (String) Block ID, for `minecraft:block` and `minecraft:falling_dust`.
  - `item`: (String) Item ID, for `minecraft:item`.
  - `color`: (String) `#RRGGBB`, for `minecraft:entity_effect`. Default: white. On 1.20.1 `speed` has no effect on tinted particles.
  - `count`: ([[Scaling]]) Without a `shape`, the particles spawned. With one, the total spread over its `points`. Default: `10`.
  - `spread`: ([[Scaling]]) Scatter on every axis. `spread_x` / `spread_y` / `spread_z` set one axis. Default: `0.0`.
  - `speed`: ([[Scaling]]) Particle motion.
  - `shape`: (String) Optional: `circle`, `disc`, `sphere` or `helix`, laid out around `position`, or `line`, running from `position` along the caster's view.
  - `points`: ([[Scaling]]) Locations in the shape. Defaults to `count`.
  - `radius`: ([[Scaling]]) Shape size. Default: `1.0`.
  - `axis`: (String) `x`, `y` or `z` (circle and disc). Default: `y`.
  - `height` / `rotations`: ([[Scaling]]) Helix only. Default: `2.0` / `2.0`.
  - `length`: ([[Scaling]]) Line only. Default: `5.0`.
  - `yaw` / `pitch`: ([[Scaling]]) Line only: degrees it turns right / up from the caster's view, as on `beam`. Default: `0`.
  - `spin`: ([[Scaling]]) Rotation per tick for circles, spheres and helixes.
- `creraces:play_sound`: Plays a sound for everyone nearby.
  - `sound`: (String) Sound ID.
  - `position`: ([[Positions]]) Default: the target, or the caster.
  - `volume` / `pitch`: ([[Scaling]]) Default: `1.0`.
  - `source`: (String) Volume slider: `master`, `music`, `records`, `weather`, `blocks`, `hostile`, `neutral`, `players`, `ambient`, `voice`. Default: `players`.
- `creraces:stop_sound`: Stops a sound.
  - `sound`: (String) Sound ID.
  - `source`: (String) As above. Default: `players`.
- `creraces:item_animation`: Triggers a visual item use animation.
  - `item`: (String) Registry ID of the item to animate.

---

## Combat & Movement

- `creraces:apply_effect`: Applies mob effects. `creraces:charmed` keeps the target looking at the caster, unable to hurt them or walk away from them; a mob walks up to the caster and waits there.
  - `effect`: (String) Mob effect ID, or `effects`: (List) objects with `effect`, `duration` and `amplifier`.
  - `duration`: ([[Scaling]]) Ticks; `-1` is infinite. Default: `200`.
  - `amplifier`: ([[Scaling]]) Default: `0`.
  - `ambient` / `visible`: (Boolean) Default: `true`.
  - `show_icon`: (Boolean) Defaults to `visible`.
  - `increment_amplifier`: (Boolean) Stacks onto an effect already present.
- `creraces:remove_effect`: Removes one `effect` or a list of `effects` (IDs).
- `creraces:damage`: Hurts the target. Allies are never hurt while friendly fire is off.
  - `amount`: ([[Scaling]]) Default: `1.0`.
  - `damage_type`: (String) Default: `minecraft:player_attack`.
  - `source`: (String) Who the damage comes from: `self`, `target` or `none`. Default: `self`.
  - `knockback`: ([[Scaling]]) Extra knockback away from the caster.
  - `disable_knockback`: (Boolean) Cancels the hit's own knockback.
- `creraces:heal`: Restores health.
  - `amount`: ([[Scaling]]) Default: `1.0`.
- `creraces:set_on_fire`: Sets the target on fire.
  - `duration`: ([[Scaling]]) Ticks. A fire already burning longer is kept. Default: `100`.
- `creraces:attribute_modifier`: Adds an attribute modifier. See **[[Attributes#attribute-modifiers]]**.
- `creraces:remove_modifier`: Removes the modifier an `attribute_modifier` action added, from whatever attribute it is on.
  - `modifier`: (String) The modifier's ID.
- `creraces:dash`: Launches the caster.
  - `strength`: ([[Scaling]]) Default: `1.0`.
  - `direction`: (String) `forward`, `backward`, `up`, `down`, `toward_target`, `away_from_target`. Default: `forward`. The target directions fall back to `forward` without a target.
  - `y_multiplier`: ([[Scaling]]) Vertical part of `forward` and `backward` dashes. Default: `0.0`.
  - `y_boost`: ([[Scaling]]) Flat vertical boost. Default: `0.0`.
  - `reset_fall`: (Boolean) Resets fall distance.
  - `glide_animation`: (Boolean) Once in open air, the caster shows the elytra gliding pose until they land or touch liquid. Movement is unchanged. A dash from the ground or underwater has 1 second to reach open air. Default: `false`.
- `creraces:apply_velocity`: Moves an entity.
  - `mode`: (String) `vector` (`x`, `y`, `z` as given), `look` (`x` along the entity's view, plus `y`), `push` (away from the caster) or `pull` (towards the caster). Default: `vector`.
  - `x` / `y` / `z`: ([[Scaling]]) Components. `push`/`pull` add `y` on top.
  - `strength`: ([[Scaling]]) For `push`/`pull`. Default: `1.0`.
  - `operation`: (String) `add` pushes, `set` replaces the motion. Default: `add`.
- `creraces:teleport`: Teleports an entity (the caster by default). Only players change dimension.
  - `position`: ([[Positions]]) Required, e.g. `{ "from": "origin", "x": "state:node_x", ... }`.
  - `dimension`: (String) Optional dimension ID.
  - `save_return_point`: (Boolean) Remembers where the player stood, so a tree gateway in the destination sends them back there. Default: `false`.
  - `safety`: (String) Where to look for room when the entity wouldn't fit at `position` (its hitbox, at its current size, would overlap something solid; water, cobwebs and plants count as room). If it fits, it goes there as normal. `up` climbs a block at a time until it fits, `down` sinks a block at a time and can end in the void, `sideways` tries the blocks around it at the same height in widening squares. Finding no room fails the teleport. Default: `none` (go there regardless).
  - `safety_range`: ([[Scaling]]) How far `sideways` looks. Default: `8`.
- `creraces:change_size`: Applies a `scale` (same shape as a race's `creraces:scale`) to a player.
- `creraces:disable_shield`: Knocks a player's shield down.
  - `duration`: ([[Scaling]]) Ticks, or `0` for vanilla's axe-hit time. Default: `60`.
- `creraces:launch_projectile`: Shoots a projectile along the caster's view.
  - `projectile`: (String) `minecraft:arrow`, `minecraft:spectral_arrow`, `minecraft:snowball`, `minecraft:egg`, `minecraft:ender_pearl`, `minecraft:fireball`, `minecraft:small_fireball`, any projectile entity ID, or an item ID (thrown as a feather-style projectile). Default: `minecraft:arrow`.
  - `damage` / `speed` / `inaccuracy`: ([[Scaling]]) Default: `1.0` each.
  - `on_hit`: (List) [[Actions]] run when the projectile hurts something, with the victim as the target and the hit as `event:damage`.
- `creraces:recall_projectiles`: Calls the caster's own projectiles back. Harpy feathers fly home; any other projectile is sent back towards the caster.
  - `radius`: ([[Scaling]]) Subject to `AOE_MAX_RADIUS` config. Default: `64.0`.
  - `projectiles`: (List) Optional entity IDs and `#tags`. Default: every owned projectile.

---

## Items & Blocks

- `creraces:modify_value`: Changes a stored number, named by exactly one of:
  - `resource`: (String) `mana`, `energy`, `grit`, `rage`, `soul`, `karma`, `coins`, `passive_cd`, `health`, `air`, `food`, `saturation`. Mana, energy, grit and rage stay between `0` and their max attribute, as health does. Attributes are changed with `attribute_modifier`.
  - `state`: (String) State ID or `self` (the casting ability's state).
  - `cooldown`: (String) Cooldown in ticks: an ability ID, any other ID used as a timer, or `self`. `"operation": "add"` with a negative value shortens it.
  - `value`: ([[Scaling]])
  - `operation`: (String) `set`, `add`, `multiply`. Default: `set`.
  - `persistent`: (Boolean) Keeps a state across deaths. Default: `false`.
  - `fail_if_insufficient`: (Boolean) A result below `0` changes nothing and fails the action, which is how costs are paid. Default: `false`.
- `creraces:give_item`: Puts `amount` of `item` in a player's inventory, dropping what doesn't fit.
- `creraces:drop_item`: Drops `amount` of `item` at `position` (default: the caster).
- `creraces:consume_item`: Takes `amount` of `item` (ID or `#tag`) from the caster, held stack first.
  - `fail_if_insufficient`: (Boolean) Too few takes nothing and fails the action. Default: `false`.
- `creraces:steal_item`: Moves an item from the target player to the caster. Use `chance` for a chance to fail.
  - `slot`: (String) `mainhand`, `offhand`, `random` (a filled hotbar slot). Default: `random`.
- `creraces:smelt_item`: Instantly smelts `amount` ([[Scaling]], default `1`) items from the caster's main hand.
- `creraces:place_block`: Places `block` at `position` (default: the caster's feet).
  - `overwrite`: (Boolean) Replaces whatever is there. Without it the spot must be free, and placing the same block again fails. Default: `false`.
  - `state`: (Object) Block state properties, e.g. `{ "facing": "north" }`.
  - `data`: (List) Block entity data: `{ "key": ..., "value": <[[Data-Values]]> }`, or `"operation": "remove"`. Store the caster as owner with `{ "type": "uuid", "property": "uuid", "entity": "self" }`.
- `creraces:break_blocks`: Breaks the block at `position`, or every block in a cube of `radius` around it.
  - `radius`: ([[Scaling]]) Subject to `BREAK_BLOCKS_MAX_RADIUS` config. Default: `0`.
  - `drop_items`: (Boolean) Default: `true`.
  - `bypass`: (Boolean) Ignores the `REMOVE_BLOCK_HARDNESS_LIMIT` config and unbreakable blocks. Default: `false`.
- `creraces:update_block`: Changes the block already at `position`: its `state` and `data` (as in `place_block`).
  - `load_chunk`: (Boolean) Loads an unloaded chunk first. Default: `true`.
- `creraces:interact_block`: Right-clicks the block at `position` (default: the interacted block).
- `creraces:enchant`: Changes an enchantment on an item.
  - `enchantment`: (String) ID, or `custom:<customization>` to read the ID from a customization.
  - `level`: ([[Scaling]]) Default: `1`.
  - `slot`: (String) `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`, or an inventory index. Default: `mainhand`.
  - `operation`: (String) `set`, `add`, `remove`. Default: `set`.
- `creraces:durability`: Changes an item's remaining durability.
  - `value`: ([[Scaling]]) Default: `1.0`.
  - `operation`: (String) `set`, `add`, `multiply`. Default: `add`.
  - `slot`: (String) As in `enchant`. Default: `mainhand`.

---

## World & Dimension

- `creraces:summon_entity`: Summons entities at `position` (default: the caster).
  - `entity_type`: (String | [[Data-Values]] | List) An entity ID; a Data Value that reads one (e.g. a type stored on the target); or a weighted pool `[{ "entity_type": "minecraft:zombie", "weight": 10 }]` picked per summon.
  - `count`: ([[Scaling]]) Capped by `MASS_SUMMON_MAX_COUNT`. Use the `random` stat for a random count. Default: `1`.
  - `spread`: ([[Scaling]]) Scatters each summon up to this many blocks and settles it on the ground. Default: `0`.
  - `tame`: (Boolean) Tames tameable mobs to the caster.
  - `natural_spawn`: (Boolean) Rolls equipment and variants like a natural spawn. Default: `false`.
  - `persistent`: (Boolean) Summoned mobs never despawn. Default: `false`.
  - `tag_data`: (List) Persistent data written before the entity enters the world: `{ "key": "...", "value": <[[Data-Values]]> }`. Values resolve against the caster and the target, not the new entity.
  - `actions`: (List) [[Actions]] run with each summoned living entity as the target.
- `creraces:summon_clones`: Summons copies of the caster that repeat their movement around `center`: turned, mirrored, offset or a little behind. They look like the caster and keep their current size. They vanish when the caster dies, changes dimension or gets 96 blocks away, and are never saved. The caster's own hits never hurt them, nor do teammates' unless friendly fire is on.
  - `clones`: (List) One entry per clone, at most 16:
    - `rotation`: ([[Scaling]]) Degrees the caster's movement is turned around `center`. Default: `0`.
    - `mirror`: (String) `none`, `left_right` or `front_back`, from the way the caster faced when casting. Default: `none`.
    - `offset`: (Object) `right` / `up` / `forward` ([[Scaling]]) blocks, from the way the caster faced when casting. Default: `0`.
    - `delay`: ([[Scaling]]) Ticks the clone lags behind, up to `100`. Default: `0`.
  - `center`: ([[Positions]]) The point movement is turned and mirrored around. A clone with no rotation, mirror or offset stands where the caster does. Default: the caster.
  - `duration`: ([[Scaling]]) Ticks until the clones vanish, `-1` until they break. Default: `200`.
  - `health`: ([[Scaling]]) Damage a clone takes from attackers before it breaks. Default: `1`.
  - `copy_abilities`: (Boolean) Clones cast every ability the caster casts, from where they stand and look, with no cost or cooldown. `self`, the `self` / `look` / `forward` [[Positions]] and aimed actions mean the clone; damage and ownership stay the caster's. Actions that only make sense on the caster (`teleport`, `modify_value`, `give_item`, the body actions, ...) are skipped, and a held `beam` fires once. Default: `false`.
  - `copy_attacks`: (Boolean) When the caster swings, each clone hits whatever is in its own reach. Default: `false`.
  - `damage_multiplier`: ([[Scaling]]) Scales copied hits and copied `damage` actions. Default: `1`.
  - `damage_to_owner`: ([[Scaling]]) Share of each hit on a clone the caster takes too. Default: `0`.
  - `distract`: (Boolean) Mobs hunting the caster near a clone go after the clone. Default: `false`.
  - `replace`: (Boolean) The caster's earlier clones vanish first. Default: `true`.
  - `on_break` / `on_expire`: (List) [[Actions]] run with the clone as `self` when it breaks (the attacker is the target) or runs out of time.
- `creraces:split_body`: Moves half of the caster's `state`, rounded down to `step`, and the same share of their health into a new body beside them that walks on its own. The owner's race sizes the body and sets its max health and addon colours from the body's own values. Bodies are saved with their chunk, never despawn and go when their owner changes race. Fails if either part would be under `min`, or the caster already has `max_parts` parts.
  - `state`: (String) The state the bodies share out.
  - `min` / `step`: ([[Scaling]]) Default: `0` (no rounding).
  - `max_parts`: ([[Scaling]]) Parts in all, the caster included. Default: `16`.
  - `copy_states` / `copy_customizations`: (List of Strings) States and customizations the body starts with a copy of, its own from then on. They trade places on every swap. Default: none.
  - `follow`: (Boolean) The body follows the caster, teleporting to them from 12 blocks behind like a tamed wolf. Default: `true`.
  - `follow_start` / `follow_stop`: ([[Scaling]]) How far away the caster gets before the body sets off, and how close it comes. Default: `3` / `1`.
  - `take_over_on_death`: (Boolean) A hit that would kill the caster moves them into their sturdiest such body instead, taking what it carries and its health. Damage nothing survives, such as `/kill`, still kills. Default: `false`.
- `creraces:merge_bodies`: Merges the caster's bodies back in, adding their `state` and health. Fails if none could be merged.
  - `state`: (String) As in `split_body`.
  - `radius`: ([[Scaling]]) Default: `2`.
  - `max`: ([[Scaling]]) The caster's state never goes above this. Default: no limit.
  - `tallies`: (List) `{ "customization": ..., "state": ... }` pairs kept as a tug of war, as by the `shift_affinity` [[Templates|template]]. Each side counts as its strongest part, and the strongest side stays ahead by its lead over the runner-up; a tie leaves none.
- `creraces:swap_body`: The caster and the target, one of their bodies, trade places, health and everything the body carries.
- `creraces:command_body`: Tells the target body, or every body with `"all": true`, to `follow`, `stay` or `toggle` (`mode`, default `toggle`).
- `creraces:remove_entity`: Silently discards the target (no death event or drops). Never removes players.
- `creraces:morph`: Transforms the player into an entity (requires Twilight Lib).
  - `entity_type`: (String) Entity ID. Leave empty to clear the morph.
  - `scale`: ([[Scaling]]) Pehkui scale. Default: `1.0`.
- `creraces:enter_pocket`: Sends the player to their personal pocket, placing its starting structure on first entry. Used inside the pocket dimension, it returns them to where they entered.
  - `dimension`: (String) Default: `creraces:pocket`.
  - `structure`: (String) Starting structure. Default: `creraces:box`.
  - `structure_x` / `structure_y` / `structure_z`: ([[Scaling]]) Structure offset from the pocket origin. Default: `0.0`.
  - `spawn_x` / `spawn_y` / `spawn_z`: ([[Scaling]]) Arrival point relative to the pocket origin. Default: `6` / `2` / `6`.
  - `return_offset_x` / `return_offset_y` / `return_offset_z`: ([[Scaling]]) Added to the return point when leaving. Default: `0.0`.
  - `condition`: ([[Conditions]]) Gates entering only, so the way home always works.
  - `blocked_message`: (String) Shown when `condition` fails. Default: `msg.creraces.pocket.entry_blocked`.
- `creraces:expand_pocket`: Adds a room through the expansion panel the player used. Succeeds only when a new room is built, so put a cost after it (opening a room that already exists is free).
  - `limit`: ([[Scaling]]) Max expansions. Default: `9`.
  - `doorway_clearance`: (Boolean) Clears a doorway between the rooms. Default: `true`.
  - `door_block`: (String) Only blocks of this type are cleared from the doorway.
  - `door_width` / `door_height` / `door_depth`: (Int) Default: `3` / `3` / `2`.
  - `faces`: (Object) Rule per direction (`north`, `south`, `east`, `west`, `up`, `down`):
    - `structure`: (String) Room template. Default: `creraces:pocket`.
    - `offset_x` / `offset_y` / `offset_z`: ([[Scaling]]) Placement offset from the panel.
    - `mode`: (String) `structure` or `shell` (a hollow box of `shell_block`). Default: `structure`.
    - `shell_block` / `shell_radius` / `shell_height`: `shell` only. Default radius `14`, height `7`.
    - `check_block`, `check_x` / `check_y` / `check_z`: If `check_block` is found at the check position, the room already exists.
  - Without `faces`, top-level `structure` and `offset_x/y/z` apply to the four horizontal directions.
- `creraces:claim_territory`: Claims the island of chunks around the interacted block (or the player) for the player's race, then runs the branch matching the result. Requires `creraces:enable_territory: true`. The chunk must lie in the race's `creraces:territory_valid_biomes` (see [[Races]]); an empty list allows any biome.
  - `leader_only`: (Boolean) Only the faction leader can claim. Default: `false`.
  - `anchor_y_offset`: (Int) Y offset from the interacted block to the root anchor. Default: `-1`.
  - `node_x_state` / `node_y_state` / `node_z_state`: (String) States the anchor is stored in on success. While the player is in the spirit realm, the biome check uses this stored position. Defaults: `creraces:node_x`, `creraces:node_y`, `creraces:node_z`.
  - `on_success` / `on_inside_own` / `on_enemy_territory` / `on_invalid_biome` / `on_not_leader`: (List) [[Actions]] for each result. `on_not_leader` always fails the action.
- `creraces:unclaim_territory`: Releases the chunk at the interacted block (or the player) if the player owns it.
- `creraces:sleep`: Puts the player to sleep without a bed.
  - `set_spawn`: (Boolean) Updates the respawn point. Default: `false`.

---

## Utility & Meta

- `creraces:command`: Runs a server command.
  - `command`: (String) `@s` becomes the caster's UUID, `@t` the target's.
  - `as_op`: (Boolean) Keeps operator permission only if the player already has it.
  - `at_entity`: (Boolean) Runs at the caster's position.
- `creraces:message`: Shows a player (the caster by default) a chat or action-bar message.
  - `text`: (String) A translation key, or text with `&` colour codes.
  - `actionbar`: (Boolean) Above the hotbar instead of in chat.
  - `values`: (List) [[Scaling]] values for the translation's `%s` arguments; literal text formats them with `%s` / `%d`, or appends them.
  - `decimals`: (Boolean) Prints values as decimals instead of whole numbers. Default: `false`.
- `creraces:open_gui`: Opens a container or menu.
  - `gui`: (String) `crafting_table`, `ender_chest`, `chest`, `barrel`, `anvil`, `furnace`, `smoker`, `blast_furnace`, `loom`, `cartography`, `grindstone`, `stonecutter`, `mirror`, `skill_wheel`, `race_selection`, `team_menu`, `debug`.
  - `radius`: ([[Scaling]]) Scan radius for block-based menus. Default: `4.0`.
- `creraces:modify_entity_data`: Writes persistent data on an entity.
  - `key`: (String) Subject to `ENTITY_DATA_KEY_MAX_LENGTH` config.
  - `value`: ([[Data-Values]])
  - `operation`: (String) `set`, `add`, `multiply` (numbers only), `remove`. Default: `set`.
- `creraces:refresh_stats`: Brings the caster's race attribute modifiers and size up to date at once instead of at the next regular check. Put it right after changing a state they scale with, before anything that reads them, such as healing to full.
- `creraces:set_customization`: Stores a customization value.
  - `customization`: (String) Customization ID.
  - `value`: ([[Data-Values]]) Literal, [[Scaling]] value, or something read off an entity; stored as text.
  - `operation`: (String) `set` or `remove`. Default: `set`.

---
*For logic control, see [[Conditions]].*
