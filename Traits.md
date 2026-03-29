# Traits

Traits are state-driven behavioral modules that provide discrete logic to a race. Unlike [[Passives]], which are primitive physiological/environmental flags, Traits are objects with recursive parameter resolution and lifecycle hooks.

> [!NOTE]
> Traits follow the global [[Engine Formatting Standards|Home]].

---

## Event-Driven Hooks
These traits execute [[Actions]] upon specific discrete engine events.

- `creraces:on_tick`: Executes [[Actions]] repeatedly based on an interval.
  - `interval`: ([[Scaling]]) Ticks between activations. Default: `20`.
  - `actions`: (List) [[Actions]] to execute.
  - `on_fail`: (List) Optional [[Actions]] to execute once when the condition becomes false.
  - `condition`: ([[Conditions]]) Optional requirement.
- `creraces:periodic`: Base for periodic traits (Domain, Tether). Usually not used directly in JSON but defines the `interval` behavior.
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
- `creraces:on_death`: Triggers when the player dies.
- `creraces:on_respawn`: Triggers when the player respawns.

---

## Stateful Modifiers & Continuous Resolution
Logic modules that maintain persistent state or provide continuous value modification while prerequisites are met.

- `creraces:permanent_effect`: Applies a mob effect while conditions are met.
  - `effect`: (String) Mob effect ID.
  - `amplifier`: ([[Scaling]])
  - `duration`: (Integer) Optional. Duration in ticks to apply the effect. Default: `60` (3 seconds).
  - `ambient` / `visible`: (Boolean)
  - `condition`: ([[Conditions]])
- `creraces:continuous_effect`: Applies an effect while a condition is met, draining resources.
  - `effect`: (String) Mob effect ID.
  - `amplifier`: ([[Scaling]])
  - `resource`: (String) `MANA`, `ENERGY`, `GRIT`, `RAGE`, `SOUL`, `STACKS`, or `NONE`.
  - `drain_rate`: ([[Scaling]]) Amount to drain per tick.
  - `duration`: ([[Scaling]]) Refresh interval/Effect duration.
  - `exhaustion_cooldown`: (String) Cooldown ID to trigger on resource depletion.
  - `exhaustion_duration`: ([[Scaling]]) Ticks for the exhaustion cooldown.
  - `on_fail`: (List) Actions to execute if resources run out or condition fails.
- `creraces:attribute_modifier`: Provides attribute bonuses. (See also: [[Actions]]).
  - `attribute`: (String) Registry ID or alias.
  - `value`: ([[Scaling]]) Amount to modify.
  - `operation`: `ADDITION`, `MULTIPLY_BASE`, `MULTIPLY_TOTAL`.
  - `condition`: ([[Conditions]]) Optional. If `managed: true` is set, this becomes a **Continuous Lifecycle Check**.
  - `managed`: (Boolean) Optional. If `true`, the trait becomes a **Managed Modifier**, periodically re-syncing its [[Scaling]] value every `interval`.
  - `interval`: (Int) Optional. Ticks between sync checks. Default: `20`.
- `creraces:flight`: Allows player flight with resource consumption.
  - `resource`: (String) Default: `NONE`. Resource type to drain.
  - `drain_rate`: ([[Scaling]]) Default: `0`. Amount to drain per tick.
  - `force_fly`: (Boolean) Default: `false`. If true, player is forced into flight mode.
  - `soggy_wings`: (Boolean) Default: `false`. Disabled in rain/water if true.
  - `exhaustion_cooldown`: (String) Cooldown ID to trigger on resource depletion.
  - `exhaustion_duration`: ([[Scaling]]) Ticks for the exhaustion cooldown.
  - `on_fail`: (List) Actions to execute on resource exhaustion.
  - `condition`: ([[Conditions]])
- `creraces:domain`: Applies actions in an area around the player periodically.
  - `radius`: ([[Scaling]]) Size of the domain.
  - `interval`: ([[Scaling]]) Ticks between pulses.
  - `actions`: (List) Actions applied to the player and entities in range.
  - `condition`: ([[Conditions]])
- `creraces:tether`: Creates a visual and logical link to a specific target type.
  - `target`: (String) Entity ID or `#tag` to target (e.g., `minecraft:cow`).
  - `radius`: ([[Scaling]]) Search radius for targets.
  - `interval`: ([[Scaling]]) Ticks between action pulses.
  - `texture`: (String) Asset path for the tether line.
  - `width`: (Float) Thickness of the tether line.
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
  - `addon_id`: (String)
  - `tint`: (String) Optional Hex color.
  - `condition`: ([[Conditions]])

---
*Explore the full catalog of [[Actions]] and [[Conditions]].*
