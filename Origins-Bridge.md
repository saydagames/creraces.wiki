# Origins Bridge

The Origins bridge turns Origins addons into CreRaces races. It is switched off with `ORIGINS_BRIDGE_ENABLED` ([[Configuration]]).

---

## How Addons Become Races
Origins addons (datapacks, or jars and zips in `mods/`) become CreRaces races while the Origins mod isn't installed.
- Each origin in `origins:origin` becomes a race with the same ID: `impact` is the difficulty, the icon item the icon and portrait. Its powers become traits, passives and abilities: `primary`/`secondary` keys take A1/A2, and other key bindings such as attack become `creraces:on_key` traits. An `inventory` power becomes a `creraces:inventory`.
- Each further layer becomes a level of sub-races under every main-layer race, e.g. `foxboi_two:kitsune/origins_backgrounds/acolyte`.
- Origins' built-in origins come along as `origins:<name>` races when an addon's layer file names them, or always with `ORIGINS_BUILTINS_ALWAYS_SHOWN`. The exception is the Human: `origins:human` is CreRaces' own `creraces:human`, which takes the further layers' sub-races in its place. A race file of your own with the same ID replaces a translated one.
- Powers that an addon's actions grant or revoke are switched on and off through a state, `<power>/granted`: the origin's own powers run until revoked, others only once granted, and `power` conditions follow the same state, or an item that gives the power; `power_type` conditions count powers on items too. `revoke_all_powers` switches off the powers the addon's own actions grant from that source; when the source is the origin itself, that means the origin's own powers.
- Powers an addon puts on items become item powers ([Item Powers](Globals#item-powers)) with the power's ID: Apoli's item data (`apoli:powers` on 1.21.1, the `Powers` tag on 1.20.1) and its `apoli:add_power` / `apoli:remove_power` loot functions work without Apoli. They are found in the items the addon's powers give and in its loot tables, item modifiers, recipes and functions. `has_power` and `power_count` item conditions become item filter keys. Keyed powers on an item run on the ability keys as `creraces:on_key` traits, and a built-in one runs its `origins:` ability with `creraces:use_ability`. Callbacks and starting equipment run with `creraces:on_power_gained` / `on_power_lost`, and resource bars show while the item works.
- An `entity_set` power becomes an entity set named after the power (`modify_entity_set` in [[Actions]]).
- Apoli's block material lists (`#apoli:material/<name>`) ship with CreRaces, copied from Apoli (MIT, by apace100), so `material` conditions and those tags work.
- What can't be translated is logged once per power: errors for unreadable data, warnings for features with no CreRaces match. Close translations are logged at info and listed under [Approximations](#approximations) below.
- Commands an addon runs are rewritten to actions where possible, otherwise run at permission level 2, as Origins runs them.

---

## Approximations

What the bridge translates close to, but not exactly like, Origins. Each one is logged at info, once per power, and counted as "approximated" in the origin's summary line. Features with no CreRaces match at all are skipped with a warning and aren't listed here.

### Modifiers

| Origins | Origins does | CreRaces does instead |
| :--- | :--- | :--- |
| `*_multiplicative`, `*_late` and `add_total_early` operations | Applies modifiers in Apoli's phases: base additions, base multipliers (additive ones summed, multiplicative ones chained), late additions, then the same on the total. | Maps them onto vanilla's three operations, so late additions count before the multipliers, and the multipliers stack like vanilla's. |
| Several modifiers on `change_resource` / `modify_resource` | Sums the additive multipliers of a phase before multiplying. | Applies each modifier to the last result, in Apoli's order, so multipliers chain. |
| `min_base` / `max_base` alongside other modifiers on damage | Keeps the base value in range before the total's modifiers. | Keeps the final value in range. |

### Powers

| Origins | Origins does | CreRaces does instead |
| :--- | :--- | :--- |
| `elytra_flight` with `render_elytra: false` | Hides the elytra. | Draws it. |
| `self_action_on_kill` with `damage_condition` | Runs only when the killing blow matches. | Runs on every kill. |
| `keep_inventory` | Keeps the items in `slots` that match `item_condition`; experience drops as usual. | Keeps every item and the experience, as the `keepInventory` gamerule does. |
| `invisibility` with `render_armor: false` | Hides worn armor too. | Armor stays visible. |
| `self_glow` with conditions or a colour | Only viewers matching `entity_condition` / `bientity_condition` see the glow, in its colour. | The Glowing effect: everyone sees it, in the team's colour or white. |
| `ignore_water` | Moves through water as on land. | The same (`unaffected_by_water`), but the player also can't drown and sees clearly under water. |
| `modify_swim_speed` | Modifies the water speed attribute. | Multiplies swimming speed and acceleration (`liquid_speed_multiplier`). |
| `origins:scare_creepers` | Creepers run from the player and only attack once hurt. | Creepers ignore the player, even when hurt, and don't run (`respected_by_entities`). |
| `action_on_item_use` with `trigger` other than `finish` | Runs when use starts, stops, or on each tick of use. | Runs when the item is finished with. |
| `action_on_block_break` with `only_when_harvested` | Runs only when the block drops its items. | Runs on every break. |
| `prevent_item_pickup` with `bientity_action_thrower`, `bientity_action_item` or `item_action` | Stops the pickup and acts on the thrower and the item. | Only stops the pickup. |
| `no_cobweb_slowdown` | Cobwebs don't slow the player. | Cobwebs are passed through (`phasing`). |
| `shader` with `toggleable` | A key switches the shader off and on. | Always on. |
| `status_bar_texture` | Replaces the HUD bars' texture. | Keeps CreRaces' HUD. |
| `modify_fov` with `affected_by_fov_effect_scale: false` | Ignores the FOV Effects setting. | Scaled by it. |
| `damage_over_time` with `onset_delay` or `protection_enchantment` | Damage begins after the delay, later for each level of the enchantment on the armor. | Damage begins at once, whatever the armor. |
| `entity_set` with a `condition` | Timed entries run out only while the condition holds. | They run out on time regardless. |
| `pose` with `priority` | The highest priority wins. | The last pose applied wins. |
| Active powers with a held (`continuous`) key | Repeat while the key is held. | Fire once per press. |
| `inventory` with a `drop_on_death_filter` that can't be read | Only matching items drop. | Every item drops. |
| `inventory` with `recoverable: false` | Its items are lost when the power is removed. | They are given back. |
| `resource` with a `min` other than 0 | The HUD bar runs from `min` to `max`. | It runs from 0. |
| `starting_equipment` with `slot` (1.21.1) | Replaces what is in the slot. | A taken slot sends the item to the inventory. |
| `prevent_item_use` with a `condition` | Blocks use only while the condition holds. | Always blocks it. |
| `prevent_sleep` with `set_spawn_point` | The bed still sets the spawn point. | It doesn't. |
| `edible_item` with `consuming_time_modifier(s)` | Changes how long eating takes. | Uses the food component's `eat_seconds`. |
| `action_on_block_place` with `place_to_condition`, `place_on_condition` or `place_on_action` | Checks and acts on the block placed against and the spot. | Only the placed block. |
| `prevent_block_place` with `place_on_condition`, `place_on_action`, `hands` or `directions` | Checks the clicked block, hand and side, and can act on the block. | Only checks the spot the block would go in. |
| `model_color` with `alpha` 1 | Tints the body. | Tints it see-through, at Twilight Lib's configured alpha. |
| `entity_group` with a `condition` | In the group only while the condition holds. | Always in it. |
| `entity_glow` with `red` / `green` / `blue` | Outlines in that colour. | Outlines in the creature's own (team) colour. |
| `overlay` with `draw_mode: nausea` | Adds the colour onto the view. | A plain wash of colour at about a third of the strength. |
| `modify_food` with `always_edible` and an `item_condition` | Only those foods can be eaten when full. | Every food can. |
| `modify_food` with food and saturation modifiers | Changes each separately. | Uses the food modifiers; saturation changes with them. |
| `phasing` with `render_type: remove_blocks` | Hides blocks near the eyes. | Leaves the view alone. |
| `modify_falling` with modifiers | Modifies the current gravity, e.g. after Slow Falling. | Sets a gravity from normal gravity. |
| `modify_break_speed` with `block_condition` | Only matching blocks. | Every block. |
| `modify_player_spawn` | Respawns without a bed in that dimension. | Sends the player there when the race is picked; respawning stays vanilla. |
| `modify_camera_submersion` to `none` | The camera acts as if out of the fluid. | The fluid's fog clears. |
| `action_on_being_used` / `prevent_being_used` with `hands` | Only those hands. | Either hand. |
| `recipe` with a `condition` | Craftable only while the condition holds. | Always craftable. |
| `item_on_item` with `result_from_on_stack` or `result_item_action` | Builds the result from the used item, then acts on it. | A fresh `result_stack`. |
| `modify_grindstone` with `output_condition`, actions or `xp_modifier` | Checks the output, runs the actions, changes the experience. | Only the result changes. |
| `replace_loot_table` with `block_condition`, `item_condition` or `bientity_condition` | Replaces only when they match. | Replaces every matching table. |
| `modify_enchantment_level` with `item_condition` | Only on matching items. | On whatever the player holds or wears. |
| `tooltip` with a `condition` | Shows only while it holds. | Always shows. |
| `modify_block_render` with a `condition` | Only while it holds. | Always. |
| `modify_block_render` with a block state (`[...]`) | Draws that state. | Draws the block's default state. |
| `modify_fluid_render` | Changes the fluid in waterlogged blocks too, only while its `condition` holds. | Waterlogged blocks keep their look, and the change always applies. |

### Actions

| Origins | Origins does | CreRaces does instead |
| :--- | :--- | :--- |
| Actions done from another entity, such as particles, projectiles, summons or a raycast from the target | That entity owns what it does. | It runs from that entity (`act_from`), but the player owns it, for teams and kill credit. |
| `spawn_entity` / `fire_projectile` with `tag` | Merges the NBT into the entity. | Leaves it off. |
| `fire_projectile` with `interval` or `start_delay` | Fires the projectiles over time. | Fires them all at once. |
| `add_velocity` with `space: local` and up or sideways parts | Turns the whole vector with the look. | Forward follows the look; up and sideways stay level. |
| `give` with `item_action` | Acts on the stack before giving it. | Gives the plain stack. |
| `give` with a `preferred_slot` that isn't a hand or armor | Tries that slot first. | Puts the item in the inventory. |
| `area_of_effect` and block areas with `shape: star` | A diamond: blocks within a walking (Manhattan) distance. | A sphere of the same radius. |
| `raycast` with `block_action`, `hit_action`, `miss_action`, `command_at_hit` or `command_along_ray` | Acts on the block hit, at the hit, on a miss and along the ray. | Only the bi-entity action on the entity it hits. |
| `explode` with `indestructible` / `destructible` that can't be read | Spares or breaks only those blocks. | Every block can be blown up. |
| `random_teleport` with `landing_block_condition`, `landing_condition` or `heightmap` | Lands only where they hold, on that heightmap. | Lands on any solid block with room to stand. |
| `drop_inventory` with `throw_randomly` | Throws items in random directions. | They fall in front of the player. |
| `replace_inventory` with stack data or `merge_nbt` | Gives the stack with its data, or merges in the old item's. | Gives the plain item. |
| `selector_action` | Acts on every entity the command selector picks. | Acts on everything within the selector's `distance`; its other arguments are ignored. |
| `spawn_effect_cloud` | A lingering cloud that affects creatures standing in it. | Gives its effects at once to everything in its radius, the maker included. |
| `grant_power` of a built-in power with an ability | The ability works once granted. | The ability works whether granted or not; its traits follow the grant. |
| `grant_power` / `revoke_power` on another entity | Any entity gains or loses the power. | Only another player of the same origin. |
| `revoke_all_powers` | Removes every power from the source. | Only powers this origin's actions grant, and its own when the source is the origin. |
| Inventory actions without `slots` | Every slot, ender chest included. | The inventory and equipment. |
| `show_toast` with `texture` | Its own background. | CreRaces' toast background. |
| Item `damage` with `ignore_unbreaking` | Unbreaking is skipped. | Unbreaking can still save durability. |
| `modify_item_cooldown` with modifiers other than `set` | Applies them to the cooldown's full length and restarts it. | Applies them to what is left of it. |
| `remove_enchantment` with `reset_repair_cost` | Resets the anvil repair cost. | Leaves it. |
| Bi-entity `add_velocity` | Velocity in a frame from the actor to the target, or the actor's rotation. | Pushes the target straight away from the player (or towards with a negative `z`), plus `y` upward; `x` is dropped. |
| Block `execute_command` | Runs at the block. | Runs as the player, where they are. |
| `spawn_particles` / `particle` options that can't be read | Draws the particle with its options, e.g. a dust colour. | Draws the plain particle. |
| `playsound ... @s` in a command | Only that player hears it. | Everyone nearby hears it. |

### Conditions

| Origins | Origins does | CreRaces does instead |
| :--- | :--- | :--- |
| `moving` with `horizontally` or `vertically` off | Checks only that kind of movement. | Any movement counts. |
| `fall_flying` | Gliding with an elytra. | Also true while flying (`creraces:flying`). |
| `swimming` | In the swimming pose. | In water. |
| `enchantment` with `calculation: sum` (the default) | Adds up the levels on every piece. | Takes the highest single piece. |
| `invisible` / `glowing` | Invisible or glowing in any way. | Has the Invisibility or Glowing effect. |
| `in_block_anywhere` with `comparison` / `compare_to` | Counts the matching blocks touched. | One is enough. |
| `submerged_in` water | The eyes are under water. | Touching water counts. |
| `submerged_in` / `fluid_height` lava | Eyes in lava / touching it. | Lava 1.5 blocks above the feet. |
| `submerged_in` / `fluid_height` other fluids | Eyes in the fluid / touching it. | The fluid 1.5 blocks above the feet / at the feet. |
| `block_state` with a number | Any number. | Values above 31 never match. |
| `inventory` with `slots` | Only those slots. | The whole inventory. |
| `inventory` with `inventory_types` other than `inventory` | Inventory powers too. | Only the player's own inventory. |
| `inventory` with `process_mode: stacks` | Counts stacks. | Counts items. |
| `riding` / `passenger` with `bientity_condition` or a count | Which vehicle, or how many passengers. | Any vehicle or passenger. |
| `raycast` | Blocks and entities, in any direction. | One kind (entities with a bi-entity condition, else blocks), along the view. |
| `power` with `source` | Only from that source. | However the player got it. |
| `distance_from_coordinates` with `round_to_digit` or `scale_distance_to_dimension` | Rounds, or scales by the dimension's coordinate scale. | Neither. |
| Block `command` | Runs at the block with no entity as its source. | The player runs it at the block. |
| `riding_root` | The bottom of the stack. | Anywhere in the stack. |
| `relative_rotation` with other rotations or `axes` | Compares the chosen rotations on those axes. | The player's view against the creature's level body direction. |
| Damage `projectile` with `projectile_condition` | Checks the projectile. | Any projectile counts. |
| Damage `attacker` | Checks the damage's attacker. | Checks the trait's target, which in damage-taken traits is the attacker. |
| Item `fuel` with `compare_to` | Compares the burn time. | Any fuel counts. |
| Item `equippable` with `equipment_slot` | Worn in that slot. | Wearable anywhere. |
