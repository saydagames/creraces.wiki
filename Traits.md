# Traits

Traits are state-driven behavioral modules that provide discrete logic to a race. Unlike [[Passives]], which are primitive physiological/environmental flags, Traits are objects with recursive parameter resolution and lifecycle hooks.

> [!NOTE]
> Traits follow the global [[Engine Formatting Standards|Home]].

---

## Event-Driven Hooks
These traits execute [[Actions]] upon specific discrete engine events.

- `creraces:on_tick`: Executes [[Actions]] repeatedly based on an interval.
  - `name`: (String) Optional stable ID for this trait instance. Used to track `on_fail` state between ticks — recommended when using `on_fail`.
  - `interval`: ([[Scaling]]) Ticks between activations. Default: `20`.
  - `actions`: (List) [[Actions]] to execute.
  - `on_fail`: (List) Optional [[Actions]] to execute once when the condition becomes false.
  - `condition`: ([[Conditions]]) Optional requirement.
- `creraces:on_hit` / `creraces:on_kill`: Triggered when attacking or killing a living entity.
  - `actions`: (List)
  - `bypass_safety`: (Boolean) Default: `false`. If true, ignores PvP/Team protection.
  - `condition`: ([[Conditions]])
- `creraces:on_hurt` / `creraces:on_death` / `creraces:on_respawn`: Triggered by health-related events.
  - `actions`: (List)
  - `condition`: ([[Conditions]])
- `creraces:on_land`: Triggered when the player lands on the ground (after falling).
  - `actions`: (List)
  - `condition`: ([[Conditions]])
- `creraces:on_item_pickup`: Triggered when an item is added to the inventory.
  - `actions`: (List)
  - `condition`: ([[Conditions]])
- `creraces:on_ability_use`: Triggered when the player activates any ability.
  - `actions`: (List)
  - `condition`: ([[Conditions]])
- `creraces:on_select`: Triggered once when the player selects this race.
  - `actions`: (List) [[Actions]] to execute.
  - `condition`: ([[Conditions]]) Optional requirement.
- `creraces:on_events`: Fires the same actions on multiple lifecycle events. Use this instead of duplicating traits across `on_respawn`, `on_select`, etc.
  - `triggers`: (List) One or more event names: `on_respawn`, `on_select`, `on_death`, `on_item_pickup`.
  - `actions`: (List) [[Actions]] to execute.
  - `condition`: ([[Conditions]]) Optional requirement.

---

## Stateful Modifiers & Continuous Resolution
Logic modules that maintain persistent state or provide continuous value modification while prerequisites are met.

- `creraces:attribute_modifier`: Provides attribute bonuses. See **[[Attributes#attribute-modifiers]]** for full parameter details.
- `creraces:flight`: Allows player flight with resource consumption.
  - `resource`: (String) Default: `NONE`. Resource type to drain.
  - `drain_rate`: ([[Scaling]]) Default: `0`. Amount to drain per tick.
  - `force_fly`: (Boolean) Default: `false`. If true, player is forced into flight mode.
  - `creraces:soggy_wings`: (Boolean) Default: `false`. Disabled in rain/water if true.
  - `soggy_condition`: ([[Conditions]]) Optional. When `soggy_wings` is `true`, this condition additionally gates whether the soggy effect is applied.
  - `exhaustion_cooldown`: (String) Cooldown ID to trigger on resource depletion.
  - `exhaustion_duration`: ([[Scaling]]) Ticks for the exhaustion cooldown.
  - `on_fail`: (List) Actions to execute on resource exhaustion.
  - `condition`: ([[Conditions]])
  - `show_bar`: (Boolean) Displays a HUD bar tracking `exhaustion_cooldown`, with `exhaustion_duration` as the max. Default: `false`. See [[Abilities#hud-overlay-bars]].
  - `bar_color`: (String) Hex color for the bar fill. Default: `0xFFAAAAAA`.
  - `label`: (String) Text shown next to the bar. Defaults to the cooldown ID's path. Not `name` — that field is the trait's own stable ID (see `creraces:on_tick` above).
- `creraces:domain`: Applies actions in an area around the player periodically.
  - `radius`: ([[Scaling]]) Size of the domain.
  - `interval`: ([[Scaling]]) Ticks between pulses.
  - `actions`: (List) Actions applied to the player and entities in range.
  - `condition`: ([[Conditions]])
- `creraces:tether`: Repeatedly runs actions on a nearby matched entity at a set interval.
  - `target`: (String) Entity ID or `#tag` to target (e.g., `minecraft:cow`).
  - `radius`: ([[Scaling]]) Search radius for targets.
  - `interval`: ([[Scaling]]) Ticks between action pulses.
  - `actions`: (List) Actions applied to the tethered target.

---

## Contextual Interaction Overrides
Modules that intercept and modify standard player-world interaction vectors.

- `creraces:block_interaction` / `creraces:block_place`: Triggers actions when interacting with or placing a specific block.
  - `block`: (String) ID or `#tag`.
  - `actions`: (List)
  - `condition`: ([[Conditions]])
- `creraces:item_interaction`: Triggers actions when right-clicking with an item.
  - `item`: (String) ID or `#tag`.
  - `actions`: (List) [[Actions]] to execute.
  - `consume`: (Boolean) If true, removes one item from stack.
  - `condition`: ([[Conditions]]) Optional requirement.
- `creraces:aquatic_movement`: Speed and buoyancy in water.
  - `speed`: ([[Scaling]])
  - `neutral_buoyancy`: (Boolean) Prevents sinking in water.
- `creraces:food_multiplier` / `creraces:damage_multiplier`: Scaling for mechanics.
  - `multiplier`: ([[Scaling]])
  - `condition`: ([[Conditions]]) (For Damage Multiplier).

---

## Cosmetics & Misc

- `creraces:addon`: Attaches a visual model from Twilight Lib.
  - `addon_id`: (String) The addon ID to attach.
  - `tint`: (String) Optional hex color override.
  - `permanent`: (Boolean) If `true`, the addon is not shown or toggleable in the Mirror GUI. Default: `false`.
  - `config`: (String) Config gate group. `"race_addons"` (default) requires `RACE_ADDONS_ENABLED`; `"lore_addons"` additionally requires `LORE_ADDONS_ENABLED`.
  - `condition`: ([[Conditions]])

---
*Explore the full catalog of [[Actions]] and [[Conditions]].*
