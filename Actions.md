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
- `creraces:repeat`: Runs `actions` `times` times ([[Scaling]], default `1`), `interval` ticks apart (default `20`), the first right away. The runs stop as a delay's would, or when the caster leaves the dimension.
  - `anchor`: ([[Positions]]) Found once, at the start; every run gets that block as the interacted block (`"from": "block"`), so a field stays where it was cast.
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
- `creraces:use_ability`: The caster uses `ability` as if from a slot, whether or not their race has it. Its condition, cost and cooldown apply (a player without a race pays no cost), and `self` means that ability. Fails when there is no such ability or it doesn't run.
- `creraces:set_flag`: Sets a flag on the caster, or with `"entity": "target"` on the target. Mobs carry flags as `creraces:<flag>` tags, which the spirit realm reads for `spirit` and `in_spirit_realm`.
  - `flag`: (String) `in_spirit_realm`, `mini_build`, `mini_build_full_scale`, `large_build`, `spirit`, `mini`, `large`.
  - `value`: (Boolean) Default: `true`.
  - `operation`: (String) `set` or `toggle`. Default: `set`.
  - `mini_build` stays off in the dimensions listed in `MINI_BUILD_DIMENSION_BLACKLIST`. With `mini_build_full_scale` also on (Mini Build: Special), full-cube blocks placed in slots show their own quarter of the full-size texture instead of the whole texture shrunk. With `large_build` on, each block the player places becomes a large block filling the 2×2×2 cell (on a grid from 0, 0, 0) holding the spot it would have gone; a real block clicked inside that cell counts as a slab, so the large block goes in the next cell out. Nothing is placed unless the whole cell is empty. Setting `in_spirit_realm` records the player's position as the return point when it turns on.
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
  - `shape`: (String) `sphere` or `cube`; their flat versions `circle` and `square`, which measure only across the ground; `ring` and `shell`, the outer edge of a circle and a sphere; `cone` and `line`, which start at `position` and point where the caster looks, `radius` blocks long; or `disc` and `wall`, which stand across the caster's view, centered on `position`: a disc faces wherever the caster looks, while a wall stays upright and reaches `radius` blocks to either side. `dome` is a shell's top half standing on `position`, and `pillar` rises `radius` blocks from it. `dot` is only the spot at `position`: the block it touches and the space just before it along the caster's view, so a dot can place a block on what the caster aims at or break or use the block itself. Round shapes measure to the closest point of each hitbox. Default: `sphere`.
  - `height`: ([[Scaling]]) How tall `circle`, `square`, `ring` and `wall` reach, centered on `position`. Default: `2` (one block up and down).
  - `angle`: ([[Scaling]]) How wide a `cone` opens, in degrees. Default: `60`.
  - `width`: ([[Scaling]]) How thick a `line`, `disc`, `wall` or `pillar` is, and how far a `ring`, `shell` or `dome` reaches in from its edge. Default: `1`.
  - `pierce_blocks`: (Boolean) `line` only: whether it goes through blocks. Otherwise it ends at the first solid one, which counts as part of it, as `beam` does. Default: `true`.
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
  - `position`: ([[Positions]]) Where a beam fired once starts. A held beam always starts at the eyes. Default: the caster's eyes.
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
  - `particle`: (String or Object) Particle ID, or a particle with its options in vanilla's form, e.g. `{ "type": "minecraft:dust", "color": [1, 0, 0], "scale": 1 }`.
  - `position`: ([[Positions]]) Default: a block above the target, or the caster when there is no target.
  - `viewer_condition`: (Condition) Only players it passes for see the particles, each checked as the target.
  - `block`: (String) Block ID, for `minecraft:block` and `minecraft:falling_dust`.
  - `item`: (String) Item ID, for `minecraft:item`.
  - `color`: (String) `#RRGGBB`, for `minecraft:entity_effect`. Default: white. On 1.20.1 `speed` has no effect on tinted particles.
  - `count`: ([[Scaling]]) Without a `shape`, the particles spawned. With one, the total spread over its points. Default: `10`, or one on each point of a shape.
  - `spread`: ([[Scaling]]) Scatter on every axis. `spread_x` / `spread_y` / `spread_z` set one axis. Default: `0.0`.
  - `speed`: ([[Scaling]]) Particle motion.
  - `shape`: (String) Optional: `circle`, `disc`, `square`, `cube` (the box's edges), `sphere` or `helix`, laid out around `position`, or `line` and `cone` (its side), running from `position` along the caster's view.
  - `points`: ([[Scaling]]) Locations in the shape. Defaults to `count`, or `10`.
  - `spacing`: ([[Scaling]]) Instead of `points`, blocks between neighbouring points, so a bigger shape gets more. At most 400 points.
  - `radius`: ([[Scaling]]) Shape size. Default: `1.0`.
  - `axis`: (String) The plane of a circle, disc or square: across `x`, `y` or `z`; `look`, facing wherever the caster looks; or `facing`, upright across the way the caster faces. Default: `y`.
  - `height`: ([[Scaling]]) How tall a helix rises. On a square or cube, makes it that tall instead (a square's along `z` when it lies flat). Default: `2.0` for a helix.
  - `fill`: (Boolean) Square only: points all across it rather than round its edge. Default: `false`.
  - `rotations`: ([[Scaling]]) Helix only. Default: `2.0`.
  - `length`: ([[Scaling]]) Line and cone. Default: `5.0`.
  - `angle`: ([[Scaling]]) Cone only: degrees it opens, as on `aoe`. Default: `60`.
  - `yaw` / `pitch`: ([[Scaling]]) Line and cone: degrees they turn right / up from the caster's view, as on `beam`. Default: `0`.
  - `pierce_blocks`: (Boolean) Line only: whether it goes through blocks; otherwise it stops at the first solid one. Default: `true`.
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
  - `duration`: ([[Scaling]]) Ticks; `-1` is infinite. Default: `200`. Instant effects, such as `minecraft:instant_health`, go off once and ignore it.
  - `amplifier`: ([[Scaling]]) Default: `0`.
  - `ambient` / `visible`: (Boolean) Default: `true`.
  - `show_icon`: (Boolean) Defaults to `visible`.
  - `increment_amplifier`: (Boolean) Stacks onto an effect already present.
- `creraces:remove_effect`: Removes one `effect` or a list of `effects` (IDs), or with `all: true` every effect.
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
  - `mode`: (String) `vector` (`x`, `y`, `z` as given), `look` (`x` along the entity's view, `z` to its left, plus `y`), `push` (away from the caster) or `pull` (towards the caster). Default: `vector`.
  - `horizontal`: (Boolean) For `look`: `x` goes straight ahead, level, whether the entity looks up or down. Default: `false`.
  - `x` / `y` / `z`: ([[Scaling]]) Components. `push`/`pull` add `y` on top.
  - `strength`: ([[Scaling]]) For `push`/`pull`. Default: `1.0`.
  - `operation`: (String) `add` pushes, `set` replaces the motion. Default: `add`.
- `creraces:teleport`: Teleports an entity (the caster by default). Only players change dimension.
  - `position`: ([[Positions]]) Required, e.g. `{ "from": "origin", "x": "state:node_x", ... }`.
  - `dimension`: (String) Optional dimension ID.
  - `save_return_point`: (Boolean) Remembers where the player stood, so a tree gateway in the destination sends them back there. Default: `false`.
  - `safety`: (String) Where to look for room when the entity wouldn't fit at `position` (its hitbox, at its current size, would overlap something solid; water, cobwebs and plants count as room). If it fits, it goes there as normal. `up` climbs a block at a time until it fits, `down` sinks a block at a time and can end in the void, `sideways` tries the blocks around it at the same height in widening squares. Finding no room fails the teleport. Default: `none` (go there regardless).
  - `safety_range`: ([[Scaling]]) How far `sideways` looks. Default: `8`.
  - `max_distance`: ([[Scaling]]) A destination in the same dimension farther than this from the entity fails the teleport.
- `creraces:swap_places`: The caster and the target trade places, each keeping its facing.
- `creraces:possess`: The caster, as a spirit, takes over the target's body (see [[Spirit-Realm#possession]]). Fails on creatures in `#creraces:unpossessable`, on players when `POSSESS_PLAYERS` is off, when `POSSESSION_ENABLED` is off, and when either side is already in a possession.
  - `upkeep`: (Object) Optional cost, paid every tick while the body is a mob; player bodies cost nothing. Each tick costs `base` + `per_health` × the body's current health, times `boss_multiplier` for creatures in `#creraces:bosses`. When the spirit can't pay, it loses its hold.
    - `resource`: (String) Default: `mana`.
    - `base` / `per_health`: ([[Scaling]]) Default: `0`.
    - `boss_multiplier`: (Number) Default: `1`.
  - `escape`: (Object) How hard a possessed player finds it to break free: a marker sweeps across a bar and they press jump while it is in the green zone. Enough hits throw the spirit out as an exorcism does; a miss takes one back.
    - `hits`: (Integer) Hits needed. Default: `5`.
    - `zone`: (Number) Share of the bar the zone covers, above 0 and up to 1. Default: `0.2`.
    - `sweep_ticks`: (Integer) Ticks the marker takes to cross the bar, at least 2. Default: `24`.
    - `stun_ticks`: (Integer) Ticks the spirit is stunned once thrown out. Default: `60`.
- `creraces:end_possession`: Ends the possession the target, or the caster without one, is part of, as spirit or as body. Fails if there is none.
  - `reveal_spirit`: (Boolean) Leaves the spirit in the normal world, as an exorcism; otherwise a spirit that came from the spirit realm goes back into it. Default: `false`.
  - `stun_ticks`: (Integer) Ticks the spirit is stunned once it is out. Default: `0`.
- `creraces:change_size`: Applies a `scale` (same shape as a race's `creraces:scale`) to a player.
- `creraces:disable_shield`: Knocks a player's shield down.
  - `duration`: ([[Scaling]]) Ticks, or `0` for vanilla's axe-hit time. Default: `60`.
- `creraces:launch_projectile`: Shoots a projectile along the caster's view.
  - `projectile`: (String) `minecraft:arrow`, `minecraft:spectral_arrow`, `minecraft:snowball`, `minecraft:egg`, `minecraft:ender_pearl`, `minecraft:fireball`, `minecraft:small_fireball`, any projectile entity ID, or an item ID (thrown as a feather-style projectile). Default: `minecraft:arrow`.
  - `damage` / `speed` / `inaccuracy`: ([[Scaling]]) Default: `1.0` each.
  - `on_hit`: (List) [[Actions]] run when the projectile hurts something, with the victim as the target and the hit as `event:damage`.
  - `on_hit_block`: (List) [[Actions]] run when the projectile strikes a block, with that block as the interacted block (`"from": "block"`).
- `creraces:recall_projectiles`: Calls the caster's own projectiles back. Harpy feathers fly home; any other projectile is sent back towards the caster.
  - `radius`: ([[Scaling]]) Subject to `AOE_MAX_RADIUS` config. Default: `64.0`.
  - `projectiles`: (List) Optional entity IDs and `#tags`. Default: every owned projectile.
- `creraces:explode`: An explosion of `power` ([[Scaling]]; TNT is `4`) at `position` (default: the caster). With the `raceGriefing` game rule off it breaks and burns nothing.
  - `destruction`: (String) `none`, `break` (blocks drop) or `destroy` (most don't). Default: `break`.
  - `fire`: (Boolean) Sets fires. Default: `false`.
  - `damage_self`: (Boolean) `false` spares the caster. Default: `true`.
  - `indestructible` / `destructible`: (List) Block IDs and `#tags` that stay standing / the only ones that can go.
- `creraces:random_teleport`: Teleports `entity` (default: the caster) to a random spot up to `width` blocks away sideways and `height` up or down ([[Scaling]], default `8` each), standing on something solid with room to stand. It tries `attempts` spots (default: twice width plus height) and runs `on_fail` (List) if none will do.
- `creraces:mount` / `creraces:dismount`: Puts `entity` (default: the caster) on `vehicle` (default: the target) / takes `entity` off what it rides.
- `creraces:riding_actions`: Runs `actions` on the vehicle (`"on": "vehicle"`, the default) or the passengers (`"on": "passengers"`) of `entity`, each as the target, for those `condition` holds for. `recursive` goes all the way up or down the stack.
- `creraces:tame` / `creraces:breed` / `creraces:leash`: The caster tames the target animal / puts it in love as food would / ties it to themselves. Each fails on a target it doesn't suit.
- `creraces:swing_hand`: Swings `hand` (`main` or `off`, default `main`) of `entity`.

---

## Items & Blocks

- `creraces:modify_value`: Changes a stored number, named by exactly one of:
  - `resource`: (String) `mana`, `energy`, `grit`, `rage`, `soul`, `karma`, `coins`, `passive_cd`, `health`, `air`, `food`, `saturation`, `exhaustion`, `fire_ticks` (ticks left burning; `0` puts the fire out), `frozen_ticks` (ticks spent freezing; at `140` the entity is frozen), `death_time` (ticks a dead creature has lain; its body goes at `20`), `fall_distance` (blocks fallen since last standing; `0` cancels the fall). Mana, energy, grit and rage stay between `0` and their max attribute, as health does. Attributes are changed with `attribute_modifier`.
  - `state`: (String) State ID or `self` (the casting ability's state).
  - `cooldown`: (String) Cooldown in ticks: an ability ID, any other ID used as a timer, or `self`. `"operation": "add"` with a negative value shortens it.
  - `value`: ([[Scaling]])
  - `operation`: (String) `set`, `add`, `multiply`, `at_least` (raises it to `value`) or `at_most` (lowers it to `value`). Default: `set`.
  - `persistent`: (Boolean) Keeps a state across deaths. Default: `false`.
  - `fail_if_insufficient`: (Boolean) A result below `0` changes nothing and fails the action, which is how costs are paid. Default: `false`.
- `creraces:give_item`: Puts `amount` of `item` in a player's inventory, dropping what doesn't fit.
  - `slot`: (String or list) Single slots to fill first, in order, as in `enchant` (not `event`). An empty slot takes the item, and one holding the same item is topped up.
  - `components`: (Object) On 1.21.1, the item's data components, as in a recipe result, e.g. `{ "minecraft:damage": 5 }`.
  - `nbt`: (String) On 1.20.1, the item's tag as SNBT, e.g. `"{Damage: 5}"`.
- `creraces:drop_item`: Drops `amount` of `item` at `position` (default: the caster).
- `creraces:consume_item`: Takes `amount` of `item` (ID or `#tag`) from the caster, held stack first.
  - `slot`: (String) Takes from this slot only (as in `enchant`); `item` is then optional.
  - `fail_if_insufficient`: (Boolean) Too few takes nothing and fails the action. Default: `false`.
- `creraces:steal_item`: Moves an item from the target player to the caster. Use `chance` for a chance to fail.
  - `slot`: (String) `mainhand`, `offhand`, `random` (a filled hotbar slot). Default: `random`.
- `creraces:smelt_item`: Instantly smelts `amount` ([[Scaling]], default `1`) items from the caster's main hand.
- `creraces:place_block`: Places `block` at `position` (default: the caster's feet). With a `shape` and the other `aoe` shape keys, it fills every free spot in that area instead.
  - `overwrite`: (Boolean) Replaces whatever is there. Without it the spot must be free, as in vanilla: replaceable, with no creature other than the caster where the new block is solid. Placing the same block again fails. Default: `false`.
  - Water placed in the Nether boils away, as from a bucket.
  - `state`: (Object) Block state properties, e.g. `{ "facing": "north" }`.
  - `data`: (List) Block entity data: `{ "key": ..., "value": <[[Data-Values]]> }`, or `"operation": "remove"`. Store the caster as owner with `{ "type": "uuid", "property": "uuid", "entity": "self" }`.
  - `lifetime`: ([[Scaling]]) Ticks until the block is removed again. `creraces:conjured_block` and `creraces:light_orb` fade on their own, even across a restart; any other block is only cleaned up while the server keeps running. `-1` keeps it for good.
  - `consume`: (Boolean) Each block placed uses up one of its item from the caster's inventory (none in creative), and goes only where it can stay. Default: `false`.
- `creraces:break_blocks`: Breaks the block at `position`, or every block in a cube of `radius` around it. With a `shape` and the other `aoe` shape keys, it breaks every block inside that area instead.
  - `radius`: ([[Scaling]]) Subject to `BREAK_BLOCKS_MAX_RADIUS` config. Default: `0`.
  - `drop_items`: (Boolean) Default: `true`.
  - `bypass`: (Boolean) Ignores the `REMOVE_BLOCK_HARDNESS_LIMIT` config and unbreakable blocks. Default: `false`.
  - `max_hardness`: ([[Scaling]]) Leaves harder blocks alone, on top of the config limit.
  - `exclude`: (List) Block IDs and `#tags` to leave alone.
  - `silk_touch` / `fortune`: (Boolean / [[Scaling]] level) Drops what a pickaxe enchanted that way would get. Default: `false` / `0`.
- `creraces:smelt_blocks`: Smelts an area (the `aoe` shape keys) as a furnace would: blocks that smelt into a block turn into it (sand into glass), others stay, and dropped items smelt a stack at a time. Changing blocks needs the `raceGriefing` game rule.
- `creraces:phase_blocks`: Makes the blocks in an area (the `aoe` shape keys) intangible for `duration` ticks ([[Scaling]], default `100`), even across a restart; a block waits to come back while a creature stands in its spot. Air, fluids, unbreakable blocks, blocks with a block entity or a second half (doors, beds) and `exclude` (IDs and `#tags`) stay. Needs the `raceGriefing` game rule.
- `creraces:update_block`: Changes the block already at `position`: its `state` and `data` (as in `place_block`).
  - `load_chunk`: (Boolean) Loads an unloaded chunk first. Default: `true`.
- `creraces:interact_block`: Right-clicks the block at `position` (default: the interacted block).
- `creraces:enchant`: Changes an enchantment on an item.
  - `enchantment`: (String) ID, or `custom:<customization>` to read the ID from a customization. Without it, the operation applies to every enchantment on the item.
  - `level`: ([[Scaling]]) Default: `1`. A level that drops to `0` or below removes the enchantment.
  - `slot`: (String) `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`, an inventory index, or `event` (the item the event is about, such as the stack `for_each_item` is on). Default: `mainhand`.
  - `operation`: (String) `set`, `add`, `remove`. Default: `set`.
- `creraces:durability`: Changes an item's remaining durability.
  - `value`: ([[Scaling]]) Default: `1.0`.
  - `operation`: (String) `set`, `add`, `multiply`. Default: `add`.
  - `slot`: (String) As in `enchant`. Default: `mainhand`.
- `creraces:set_item`: Puts `count` ([[Scaling]], default `1`) of `item` in `slot` (as in `enchant`; default `mainhand`) of `entity`. `minecraft:air` empties it.
- `creraces:for_each_item`: Runs `actions` once for each filled stack in `slots` (default `["inventory"]`) of `entity`. During each run that stack is the event item: actions change it with `"slot": "event"`, and `condition` picks stacks with `event_item`.
  - `per_item`: (Boolean) Runs once per item in the stack instead. Default: `false`.
  - `limit`: (Integer) Stops after this many runs. Default: no limit.
- `creraces:merge_item_data`: Merges `data` (SNBT, e.g. `"{charge: 2}"`) into the custom data of the item in `slot` (as in `enchant`).
- `creraces:modify_item`: Runs the data pack item modifier `modifier` (an ID) on the item in `slot`.
- `creraces:item_power`: Puts the item power `power` on the item in `slot` (as in `enchant`), for `power_slot` (default `any`; see [[Globals#item-powers]]), replacing one for the same slot. `hidden` and `negative` (Booleans) change how its tooltip shows it. With `"operation": "remove"` it takes the power off instead: from `power_slot`, or from every slot when none is given.
- `creraces:item_cooldown`: Changes the cooldown of the item type in `slot`. `ticks` ([[Scaling]]) with `operation`: `set` (the default), or `add` / `multiply` on the time left. At `0` or less the cooldown ends.
- `creraces:drop_inventory`: Drops the player's stacks in `slots` (default `["inventory"]`) that match `item` (ID or `#tag`; every stack without it), `amount` of each when given.
- `creraces:bonemeal`: Grows the block at `position` as bone meal would.
- `creraces:harvest`: Picks every ripe crop in an area (the `aoe` shape keys): it drops what breaking it would and grows again from the start. Crops, nether wart, cocoa and sweet berry bushes. Needs the `raceGriefing` game rule.
- `creraces:convert_blocks`: Turns blocks in an area (the `aoe` shape keys) into others. Needs the `raceGriefing` game rule.
  - `conversions`: (List) `{ "from": <ID or #tag>, "state": { "level": "0" }, "to": <ID> }`; `state` is optional and lists properties the block must have. The first that fits a block is used.
- `creraces:collect_items`: Brings the items lying in an area (the `aoe` shape keys) to the caster's feet.
- `creraces:block_area`: Runs `actions` once for every block in an area (the `aoe` shape keys: `radius`, `shape`, `position`, ...) that `condition` holds for, with that block as the `block` position (`"from": "block"`).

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
  - `lifetime`: ([[Scaling]]) Ticks until each summon vanishes, even across a restart. `-1` keeps it for good.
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
  - `max_parts`: ([[Scaling]]) Parts in all, the caster included. Never more than the `MAX_BODIES` [[config|Configuration]] plus one. Default: `16`.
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
  - `tint`: (String) `#RRGGBB` or a `{customization}` placeholder. Colours the morph where its texture has a tint mask.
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

- `creraces:act_from`: Runs `actions` from the target, as clones do: `self`, the `self` / `look` / `forward` [[Positions]] and aimed actions mean it, so an `aoe` is around it and a `raycast` follows its view. The caster still owns the damage and kills, and caster-only actions are skipped. Fails without a target. The `source` target filter is the entity acted from.
- `creraces:command`: Runs a server command.
  - `command`: (String) `@s` becomes the caster's UUID, `@t` the target's.
  - `as_op`: (Boolean) Keeps operator permission only if the player already has it.
  - `at_entity`: (Boolean) Runs at the caster's position.
  - `permission_level`: (Integer) Runs at this level, only for commands an installed Origins addon declares; anything else runs as usual and is warned about once.
- `creraces:message`: Shows a player (the caster by default) a chat or action-bar message.
  - `text`: (String) A translation key, or text with `&` colour codes. Also accepts a JSON text component.
  - `actionbar`: (Boolean) Above the hotbar instead of in chat.
  - `toast`: (Boolean) Shows `text` as the title of a toast in the corner. Its background is `textures/screens/message_toast.png`, which resource packs can replace.
    - `description`: The line under the title, in the same forms as `text`.
    - `icon`: (String) An item ID shown beside the text.
    - `duration`: (Integer) Ticks on screen. Default: `100`.
  - `values`: (List) [[Scaling]] values for the translation's `%s` arguments; literal text formats them with `%s` / `%d`, or appends them.
  - `decimals`: (Boolean) Prints values as decimals instead of whole numbers. Default: `false`.
- `creraces:modify_entity_set`: Changes the caster's entity set `set`. A set is a named list of entities (the name ignores case), kept on the server and saved with the player. A creature that dies leaves every set. The `entity_set` trait ([[Traits]]) runs actions as entities join and leave.
  - `operation`: (String) `add` lists `entity` (default `target`), `remove` takes it off, `clear` empties the set. Default: `add`.
  - `duration`: ([[Scaling]]) Ticks until an added entity leaves again. Default: it stays.
- `creraces:entity_set_actions`: Runs `actions` once for each loaded entity of `set`, oldest first, with that entity as the target.
  - `condition`: Skips entities it fails for.
  - `limit`: (Integer) Stops after this many entities.
  - `reverse`: (Boolean) Newest first. Default: `false`.
- `creraces:open_inventory`: Opens one of the caster's own inventories: `inventory`, the ID of a `creraces:inventory` trait their race has ([[Traits]]).
- `creraces:game_event`: Sets off the game event `event` (an ID) from `entity` (default: the caster), for sculk sensors and `on_game_event` traits to hear.
- `creraces:trigger_advancement`: Reports the race event `event` (String) to the caster's advancements. Any advancement with a `creraces:race_event` criterion naming that event is granted; firing it again does nothing. Advancements can also use `creraces:race_chosen`, with an optional `race` ID, which fires when a player takes a race and on login.
- `creraces:award_stat`: Adds `amount` ([[Scaling]]) to the player's custom statistic `stat`, e.g. `minecraft:jump`.
- `creraces:open_gui`: Opens a container or menu.
  - `gui`: (String) `crafting_table`, `ender_chest`, `chest`, `barrel`, `anvil`, `furnace`, `smoker`, `blast_furnace`, `loom`, `cartography`, `grindstone`, `stonecutter`, `mirror`, `skill_wheel`, `race_selection`, `team_menu`, `debug`, `shop`.
  - `radius`: ([[Scaling]]) Scan radius for block-based menus. Default: `4.0`.
  - `shop`: (ResourceLocation) With `"gui": "shop"`, the [[Shops]] file to open. Fails when no such shop is loaded.
- `creraces:modify_entity_data`: Writes persistent data on an entity.
  - `key`: (String) Subject to `ENTITY_DATA_KEY_MAX_LENGTH` config.
  - `value`: ([[Data-Values]])
  - `operation`: (String) `set`, `add`, `multiply` (numbers only), `remove`. Default: `set`.
- `creraces:refresh_stats`: Brings the caster's race attribute modifiers and size up to date at once instead of at the next regular check. Put it right after changing a state they scale with, before anything that reads them, such as healing to full.
- `creraces:set_customization`: Stores a customization value. A new value for one of the race's own customizations swaps its addons and refreshes stats at once; setting the value it already holds does nothing.
  - `customization`: (String) Customization ID.
  - `value`: ([[Data-Values]]) Literal, [[Scaling]] value, or something read off an entity; stored as text.
  - `operation`: (String) `set` or `remove`. Default: `set`.

---
*For logic control, see [[Conditions]].*
