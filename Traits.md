# Traits

Traits are state-driven behavioral modules that provide discrete logic to a race. Unlike [[Passives]], which are primitive physiological/environmental flags, Traits are objects with recursive parameter resolution and lifecycle hooks.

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
- `creraces:on_death`: The player died. The killer (if any) is the target, so name `"entity": "self"` for the player; `damage_type` reads the killing blow. It runs before respawning resets resources and states.
- `creraces:on_land`: The player landed. The block landed on is the `block` position; `event:fall_distance` is how far they fell.
- `creraces:on_item_pickup`: The player picked an item up; `event_item` and `event:item_count` read it.
- `creraces:on_ability_use`: The player used an ability; `event_ability` reads which.
- `creraces:on_respawn` / `creraces:on_select`: The player respawned / picked this race.

---

## Stateful Modifiers & Continuous Resolution
Logic modules that maintain persistent state or provide continuous value modification while prerequisites are met.

- `creraces:keep_effect`: Keeps one `effect` (with `amplifier`) or a list of `effects` on the player while `condition` holds, checked every `interval` ticks (default `1`). It only ever removes the copy it added: a potion of the same effect is left alone, and if a stronger potion covers it, its own copy goes once the potion runs out.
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
- `creraces:food_multiplier`: Multiplies food from eating by `multiplier` ([[Scaling]]) while `condition` holds. Several multiply together.

---

## Contextual Interaction Overrides
Modules that intercept and modify standard player-world interaction vectors.

- `creraces:block_interaction` / `creraces:block_place`: Runs `actions` when the player right-clicks or places `block` (ID or `#tag`), with that block as the `block` position. A completed `block_interaction` takes over the click.
- `creraces:item_interaction`: Runs `actions` when the player uses `item` (ID or `#tag`).
  - `consume`: (Boolean) Uses one up when the actions complete. Default: `false`.
- `creraces:aquatic_movement`: Buoyancy in water.
  - `neutral_buoyancy`: (Boolean) Prevents sinking in water. Default: `false`.

---

## Cosmetics & Misc

- `creraces:addon`: Attaches a visual model from Twilight Lib.
  - `addon`: (String) The addon ID to attach. Supports `{customization}` placeholders.
  - `tint`: (String) Optional `#RRGGBB` color, or a `{customization}` placeholder holding one.
  - `config`: (String) Config gate group. `"race_addons"` (default) requires `RACE_ADDONS_ENABLED`; `"lore_addons"` additionally requires `LORE_ADDONS_ENABLED`.

---
*Explore the full catalog of [[Actions]] and [[Conditions]]. Every trait block on this page also works inside a [[Globals]] handler, applied to all players regardless of race.*
