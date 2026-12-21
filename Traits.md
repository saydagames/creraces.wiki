# Traits

Traits are objects with a `type`, listed under a race's category keys or `creraces:traits`.

> [!NOTE]
> Traits follow the global [[Engine Formatting Standards|Home]].

## Shared Fields
- `id`: (String) The trait's identity: the key for its timers, cooldown, `on_fail` state and attribute modifier. Without one, the trait's place in the file is used (`category/index`), which changes if the list is reordered. Set it on any trait that keeps state.
- `condition`: ([[Conditions]]) Optional requirement.

---

## Event-Driven Hooks
These traits run [[Actions]] when an event happens and `condition` holds. Every event trait also takes `cooldown` ([[Scaling]], ticks): after it fires, it can't fire again until the cooldown runs out.

- `creraces:on_tick`: Runs `actions` every `interval` ticks while `condition` holds.
  - `interval`: ([[Scaling]]) Default: `20`.
  - `on_fail`: (List) [[Actions]] run once each time the condition stops holding.
- `creraces:on_hit`: The player hurt an entity, which is the target. `event:damage` and `damage_type` read the hit.
  - `targets`: Which victims count. Default: `["enemies"]`. See [[Target-Filter]].
- `creraces:on_kill`: The player killed an entity, which is the target.
  - `targets`: Default: `["enemies"]`.
- `creraces:on_hurt`: The player was hurt. The attacker (if any) is the target; `event:damage` and `damage_type` read the hit.
  - `targets`: Which attackers count. Default: `["all"]`.
  - Damage dealt by the actions of `on_hit` and `on_hurt` fires neither trait again, so a trait can hurt its own player.
  - Both fire only for hits that land: `on_hurt` just before the damage is applied, `on_hit` once the hit is done. Hits stopped by invulnerability frames, a shield or Fire Resistance, and hits that deal no damage, fire neither.
  - Damage that `on_hit` actions deal to the victim adds to the hit in full, without another knockback. A projectile's `on_hit` and the `on_entity_hurt` global work the same way.
- `creraces:on_death`: The player died. The killer (if any) is the target, so name `"entity": "self"` for the player; `damage_type` reads the killing blow. It runs before respawning resets resources and states.
- `creraces:on_land`: The player landed. The block landed on is the `block` position; `event:fall_distance` is how far they fell.
- `creraces:on_item_pickup`: The player picked an item up; `event_item` and `event:item_count` read it, and the target is whoever threw it, when known. With `cancel: true` the item stays on the ground instead, and the actions run each time the player touches it.
- `creraces:on_ability_use`: The player used an ability; `event_ability` reads which.
- `creraces:on_respawn` / `creraces:on_select`: The player respawned / picked this race.
- `creraces:on_wake_up`: The player woke up. The bed is the `block` position.
- `creraces:on_new_day`: A new world day began (sunrise) while the player was online. The first check after joining only notes the day, so days spent offline never run it.
- `creraces:on_item_use`: The player finished using an item they held the use key on, such as eating or drinking; `event_item` reads the item as it was.
- `creraces:on_block_break`: The player is breaking a block, which is still there: it is the `block` position, and `event_item` reads their tool.
- `creraces:prevent_death`: A blow would kill the player: they are left at half a heart instead, before any totem, and the actions run. `damage_type` and `event:damage` read the blow, and the attacker is the target.
- `creraces:on_key`: The player pressed the key binding `key`, by its name (`key.attack`, `key.use`, `key.loadToolbarActivator`, ...), on whatever key they bound it to. The key still does its usual job. With `continuous: true` it runs every tick the key is held.
- `creraces:on_deselect`: The player is leaving this race, which is still theirs until the actions finish.
- `creraces:on_power_gained` / `creraces:on_power_lost`: Something the player wears or holds started giving them the item power `power` / nothing gives it any more. In an item power's own file, `power` defaults to that power. See [[Globals#item-powers]].
- `creraces:on_interacted_with`: Another player right-clicked this one. They are the target, and `event_item` reads what they hold. With `cancel: true` nothing else comes of the click.
- `creraces:entity_set`: Runs `on_add` when `modify_entity_set` adds a new entity to `set`, and `on_remove` when one is removed or its time runs out. The entity is the target, and there is none when it isn't loaded. A creature that dies leaves the set without `on_remove`.
- `creraces:on_game_event`: A game event that sculk could hear happened within `radius` ([[Scaling]], default `16`, at most `64`): one of `events` (game event IDs or `#tags`; any event without it). Whatever set it off is the target, and where it happened is the `block` position. Steady events such as steps fire often, so give it a `cooldown`.

---

## Modifiers

- `creraces:keep_effect`: Keeps one `effect` (with `amplifier`) or a list of `effects` on the player while `condition` holds, checked every `interval` ticks (default `1`). It never removes a copy it didn't add.
  - `ambient` / `visible` / `show_icon`: As in `apply_effect`.
- `creraces:attribute_modifier`: A race attribute modifier, re-evaluated every second. See **[[Attributes#attribute-modifiers]]**.
- `creraces:flight`: Lets the player fly.
  - `resource`: (String) Resource drained while flying, e.g. `mana`. Default: none.
  - `drain_rate`: ([[Scaling]]) Per tick of flight. Default: `0`.
  - `hover_drain_rate`: ([[Scaling]]) Per tick once they have held still for a quarter second; turning doesn't count as moving. Default: `drain_rate`.
  - `force_fly`: (Boolean) Keeps the player airborne. Default: `false`.
  - `blocked_by_effects`: (List) Effect IDs that ground the player, counted as a flight failure.
  - `exhaustion_cooldown`: (String) Cooldown ID set when flight fails, which the condition can wait on.
  - `exhaustion_duration`: ([[Scaling]]) Ticks for that cooldown.
  - `on_fail`: (List) [[Actions]] run once when flight fails.
- `creraces:damage_multiplier`: Changes damage the player takes while `condition` holds: `add` ([[Scaling]], default `0`) is added, then the sum is multiplied by `multiplier` ([[Scaling]]) and kept between `at_least` and `at_most` ([[Scaling]], optional). `set` ([[Scaling]], optional) replaces the damage instead. With `dealt: true` it changes the damage the player deals instead, and the one hit is the target. Otherwise the attacker is the target, and `damage_type` reads the incoming hit, e.g. fire immunity: `"multiplier": 0` with `{ "type": "creraces:damage_type", "damage_type": "#minecraft:is_fire" }`.
- `creraces:passives`: Grants race [[Passives]], written with the same keys, while `condition` holds, e.g. `"creraces:unaffected_by_lava": true` for a fire form. Switches and lists add to the race's own; a number or interval replaces it. Checked every 5 ticks.
- `creraces:mining`: Changes mining while `condition` holds for the block being mined (the `block` position): `speed` ([[Scaling]]) multiplies how fast it breaks, and `harvest` `true` makes it drop as if mined with the right tool, `false` never.
- `creraces:effect_modifier`: Changes effects the player gets while `condition` holds: `duration` ([[Scaling]]) multiplies how long they last and `amplifier` ([[Scaling]]) adds to their level. `effects` (List) limits it to these effect IDs or `#tags`. Effects that last forever keep doing so.
- `creraces:food_multiplier`: Multiplies food from eating by `multiplier` ([[Scaling]]) while `condition` holds. Every one that holds applies, multiplied together. The condition sees the food as `creraces:event_item`.
- `creraces:slipperiness`: Multiplies how slippery the ground is by `multiplier` ([[Scaling]]) while `condition` holds for the block walked on (the `block` position). Most blocks are `0.6` and ice `0.98`, so higher slides further.
- `creraces:pass_through_entities`: The player and the creatures `condition` holds for (the target; every one without it) neither push nor block each other.
- `creraces:enchantment_bonus`: Adds `levels` ([[Scaling]], default `1`) of `enchantment` to the player while `condition` holds, where the game asks how enchanted the wearer is, such as Respiration or Depth Strider on 1.20.1. A tool's own enchantments stay as they are, and 1.21.1 reads most enchantments from the item itself, so it counts in fewer places there.
- `creraces:loot_table`: While `condition` holds, `replace` maps table IDs (regular expressions) to the table rolled instead, e.g. `{ "minecraft:blocks/gravel": "minecraft:blocks/diamond_block" }`. It applies to blocks the player breaks, chests they open, creatures they kill and fish they catch. A table is known by its `random_sequence`, which vanilla's and generated tables have.

---

## Interaction
- `creraces:inventory`: An inventory of the player's own, opened with `open_inventory` ([[Actions]]). Its items are saved with the player and kept on respawn; a player whose race no longer has it gets them back.
  - `inventory`: (ID) Required. Races sharing an ID share the items.
  - `title`: (Text) Default: `container.inventory`.
  - `columns` / `rows`: (Integer) Up to 9 by 6. Default: 9 by 3.
  - `drop_on_death`: (Boolean) Its items drop with the player's own, unless those are kept. Default: `false`.
  - `drop_filter`: (List) Item IDs or `#tags`: only these drop.

- `creraces:block_interaction` / `creraces:block_place`: Runs `actions` when the player right-clicks or places `block` (ID or `#tag`), with that block as the `block` position. A completed `block_interaction` takes over the click. `block_place` without `block` is any block; with `cancel` the block isn't placed while `condition` holds, and the actions run instead, with the spot it would have gone in as the `block` position.
- `creraces:entity_interaction`: Runs `actions` when the player right-clicks an entity, with that entity as the target. A completed run takes over the click.
  - `targets`: Which entities count. Default: `["all"]`. See [[Target-Filter]].
  - Entity conditions here read the clicked entity; use `"entity": "self"` to check the player, e.g. their sneaking.
- `creraces:item_interaction`: Runs `actions` when the player uses `item` (ID or `#tag`).
  - `consume`: (Boolean) Uses one up when the actions complete. Default: `false`.
  - `use_time`: (Integer) Ticks the item is held in use first, like food (food takes `32`). The actions run once it is done; letting go early runs nothing. Items with their own use, such as bows, keep it. Default: `0` (at once).
  - `animation`: (String) How a held use looks and sounds: `eat` or `drink`. Default: `eat`.
  - To feed the player as food does, add `modify_value` actions on the `food` and `saturation` resources.
- `creraces:aquatic_movement`: Buoyancy in water.
  - `neutral_buoyancy`: (Boolean) Prevents sinking in water. Default: `false`.

- `creraces:recipe`: A crafting recipe only this race can make. `recipe` is written as in a datapack recipe file, shaped or shapeless, with an optional `id` that `creraces:crafting` can name it by. The result's item may be written `item` or `id` on either version. Where a vanilla recipe fits the same grid, vanilla's wins.
- `creraces:crafting`: While `condition` holds, crafting `recipe` (an ID), or a result that is one of `items` (IDs or `#tags`), gives `result` (`{ "item", "count" }`) instead, and `actions` run each time the player takes it out.
- `creraces:item_on_item`: Clicking an item from `using` onto one from `on` in an inventory (IDs or `#tags`; any item without them), while `condition` holds, uses up `use_up` of the first and `use_up_on` of the second, gives `result` and runs `actions`; the click does nothing else. `click` is `right` (default) or `left`.
- `creraces:grindstone`: While `condition` holds, the player's grindstone gives `result` for an item from `top` in the top slot and one from `bottom` in the bottom slot (IDs or `#tags`; anything, even nothing, without them).

---

## Cosmetics & Misc

- `creraces:addon`: Attaches a visual model from Twilight Lib.
  - `addon`: (String or List of Strings) The addon ID, or several, to attach. Several are shown and tinted alike, e.g. `["opaque_body", "chest"]`. Supports `{customization}` placeholders.
  - `tint`: (String) Optional `#RRGGBB` color, a `{customization}` placeholder holding one, or `addon:<id>` for another addon's current colour (what this race's traits give it, else the colour stored for it).
  - Several `addon` traits can share one addon, e.g. one per form: it shows while any of their conditions hold, tinted by the first that does.
- `creraces:tint`: Colours addons without showing or hiding them, e.g. a chest only some players have: whoever has it sees it in this colour. Rechecked as the race goes on, and it takes over the colour from any `creraces:addon` trait on the same addon. Changing race puts addons only other races tint back to white.
  - `addon`: (String or List of Strings) The addon ID, or several.
  - `tint`: (String) Required. Same forms as `creraces:addon`'s, e.g. `"addon:opaque_body"` to match the body.
  - `condition`: Optional.
- `creraces:hide_entities`: The player can't see creatures `condition` holds for; the creature is the target. Only their own client stops drawing them.
- `creraces:glowing_entities`: Creatures `condition` holds for glow for the player, as with the Glowing effect; the creature is the target.
- `creraces:unselectable_entities`: The player's crosshair passes through creatures `condition` holds for (the creature is the target), so they can't hit or use them and reach what is behind instead.
- `creraces:screen_overlay`: Colours the player's screen while `condition` holds: `color` (`#RRGGBB`) at `strength` ([[Scaling]], 0 to 1, default `0.5`), or a `texture` stretched over the view in that colour.
- `creraces:shader`: Puts a post-processing `shader` over the player's view while `condition` holds, e.g. `minecraft:shaders/post/invert.json`. The first one that holds is used.
- `creraces:block_render`: The player sees `blocks` (IDs or `#tags`) drawn as `render_as` (a block ID; `minecraft:air` hides them), e.g. ores as stone. Only their own client draws the world differently.
- `creraces:item_tooltip`: Adds `text` (a text, or a list of lines) to the tooltips of `items` (IDs or `#tags`; every item without it), for this race's players only.
- `creraces:ambient_particles`: Particles that keep coming off the player, such as the fairies' sparkle. Each client spawns them, so nobody sees them for spectators or for players they can't see, nor for invisible players unless `visible_while_invisible` is `true`.
  - `particle`: (String) Particle ID, with `block` / `item` as in `spawn_particles`.
  - `tint`: (String) Optional `#RRGGBB` color, or a `{customization}` placeholder holding one.
  - `count`: (Integer) Particles each time. Default: `1`.
  - `interval`: (Integer) Ticks between them. Default: `1`.
  - `spread`: (Number) Scatter on every axis; `spread_x` / `spread_y` / `spread_z` set one axis. Default: `0.1`.
  - `speed`: (Number) Particle motion. Default: `0.01`.
  - `height`: (Number) Where on the player they appear, as a share of their height. Default: `0.5`.
  - `offset_x` / `offset_z`: (Number) Blocks east and south of the player. Default: `0`.
  - `visible_in_first_person`: (Boolean) Whether the player sees their own while in first person. Default: `false`.
  - `viewer_condition`: (Condition) Only players it passes for see them, each checked as the target.

---
*Every trait here also works inside a [[Globals]] handler.*
