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
- `creraces:on_item_pickup`: The player picked an item up; `event_item` and `event:item_count` read it.
- `creraces:on_ability_use`: The player used an ability; `event_ability` reads which.
- `creraces:on_respawn` / `creraces:on_select`: The player respawned / picked this race.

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
- `creraces:damage_multiplier`: Multiplies damage the player takes by `multiplier` ([[Scaling]]) while `condition` holds. The attacker is the target, and `damage_type` reads the incoming hit, e.g. fire immunity: `"multiplier": 0` with `{ "type": "creraces:damage_type", "damage_type": "#minecraft:is_fire" }`.
- `creraces:passives`: Grants race [[Passives]], written with the same keys, while `condition` holds, e.g. `"creraces:unaffected_by_lava": true` for a fire form. Switches and lists add to the race's own; a number or interval replaces it. Checked every 5 ticks.
- `creraces:food_multiplier`: Multiplies food from eating by `multiplier` ([[Scaling]]) while `condition` holds. Several multiply together.

---

## Interaction

- `creraces:block_interaction` / `creraces:block_place`: Runs `actions` when the player right-clicks or places `block` (ID or `#tag`), with that block as the `block` position. A completed `block_interaction` takes over the click.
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

---

## Cosmetics & Misc

- `creraces:addon`: Attaches a visual model from Twilight Lib.
  - `addon`: (String or List of Strings) The addon ID, or several, to attach. Several are shown and tinted alike, e.g. `["opaque_body", "chest"]`. Supports `{customization}` placeholders.
  - `tint`: (String) Optional `#RRGGBB` color, a `{customization}` placeholder holding one, or `addon:<id>` for another addon's current colour (what this race's traits give it, else the colour stored for it).
  - Several `addon` traits can share one addon, e.g. one per form: it shows while any of their conditions hold, tinted by the first that does.
  - `config`: (String) Config gate group. `"race_addons"` (default) requires `RACE_ADDONS_ENABLED`; `"lore_addons"` additionally requires `LORE_ADDONS_ENABLED`.
- `creraces:tint`: Colours addons without showing or hiding them, e.g. a chest only some players have: whoever has it sees it in this colour. Rechecked as the race goes on, and it takes over the colour from any `creraces:addon` trait on the same addon. Changing race puts addons only other races tint back to white.
  - `addon`: (String or List of Strings) The addon ID, or several.
  - `tint`: (String) Required. Same forms as `creraces:addon`'s, e.g. `"addon:opaque_body"` to match the body.
  - `condition`: Optional.
- `creraces:ambient_particles`: Particles that keep coming off the player, such as the fairies' sparkle. Each client spawns them, so nobody sees them for spectators or for players they can't see.
  - `particle`: (String) Particle ID, with `block` / `item` as in `spawn_particles`.
  - `tint`: (String) Optional `#RRGGBB` color, or a `{customization}` placeholder holding one.
  - `count`: (Integer) Particles each time. Default: `1`.
  - `interval`: (Integer) Ticks between them. Default: `1`.
  - `spread`: (Number) Scatter on every axis; `spread_x` / `spread_y` / `spread_z` set one axis. Default: `0.1`.
  - `speed`: (Number) Particle motion. Default: `0.01`.
  - `height`: (Number) Where on the player they appear, as a share of their height. Default: `0.5`.
  - `visible_in_first_person`: (Boolean) Whether the player sees their own while in first person. Default: `false`.

---
*Every trait here also works inside a [[Globals]] handler.*
