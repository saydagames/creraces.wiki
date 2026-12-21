# Attributes

Attributes added by CreRaces.

> [!NOTE]
> Attributes follow the global [[Engine Formatting Standards|Home]].

---

## Apothic Attributes

With Apothic Attributes loaded, some attributes redirect to its equivalents; see the [routing table](#apothic-attributes-routing-table). `creraces:crit_rate` and Apothic's percentages are written 0-100 in JSON (`20` = 20%).

---

## Attribute Catalog

### RPG Stats (Core)
- `creraces:ability_power`: Scales abilities. Range: `0.0 - 1000.0`.
- `creraces:attack_damage`: Each point adds 0.2% vanilla attack damage at default config. Range: `0.0 - 1000.0`.
- `creraces:ability_haste`: Reduces ability cooldowns by this percentage, capped by `ABILITY_HASTE_CAP` (default `40.0`). Range: `0.0 - 100.0`.
- `creraces:crit_rate`: Chance for any hit to crit, written in percent (`25` = 25%). Default: `5`, as in Apothic Attributes. Above 100% a hit can crit again, each extra crit adding 85% of the previous bonus.
- `creraces:crit_damage`: Damage multiplier of a crit. Default: `1.5` (150%). Vanilla jump crits deal at least this much.

Damage types in `#creraces:cannot_critically_strike` never crit (default: `#minecraft:bypasses_invulnerability`). The crit system and toughness's effect on armor pierce and shred are adapted from Apothic Attributes by Shadows_of_Fire (MIT License).

### Resources
- `creraces:max_mana`: Maximum mana capacity. Default: `500.0`.
- `creraces:max_energy`: Maximum energy capacity. Default: `200.0`.
- `creraces:max_rage`: Maximum rage capacity. Default: `100.0`.
- `creraces:max_grit`: Maximum grit capacity. Default: `100.0`.

### Regeneration & Decay
Control how quickly resources recover or drain over time.
- `creraces:mana_regeneration`: Flat mana regained per second. Default: `0.1`.
- `creraces:energy_regeneration`: Flat energy regained per second. Default: `0.25`.
- `creraces:rage_decay`: Rate at which rage decreases when out of combat. Default: `0.25`.
- `creraces:grit_decay`: Rate at which grit decreases over time. Default: `0.25`.

### Combat & Vitality
- `creraces:healing_received`: Multiplier for all incoming healing (e.g., 0.6 = 40% reduction).
- `creraces:magic_resist`: Flat value that reduces incoming magical damage.
- `creraces:armor_pierce`: Flat value that bypasses a portion of target armor.
- `creraces:magic_pierce`: Flat value that bypasses a portion of target magic resistance.
- `creraces:armor_shred`: Percentage reduction applied to the target's total armor. Range: `0.0 - 1.0`.
- `creraces:magic_shred`: Percentage reduction applied to the target's magic resistance. Range: `0.0 - 1.0`.
- `minecraft:generic.armor`: Vanilla armor value. Reduces incoming physical damage.
- `minecraft:generic.armor_toughness`: Vanilla armor toughness. Against physical hits from a mob or player it reduces no damage; instead each point weakens armor pierce and shred by 2%, up to 60%.

### Special
- `creraces:double_jump`: Extra air jumps.
- `creraces:spell_balance`: Added to every crafted spell's total, which must end at `0` or below to cast; `-10` lets a caster use spells worth up to `+10`. The Elf has `-10`. See [[Spellcrafting]].

- `creraces:jump_strength` (1.20.1 only): How hard the player jumps, `0.42` by default, as 1.21's `minecraft:generic.jump_strength`.
- `creraces:block_break_speed` (1.20.1 only): Multiplies how fast the player breaks blocks, as 1.21's `minecraft:player.block_break_speed`.

### Other Attributes
For current health in a [[Scaling]] value use `resource:health`; maximum health is the vanilla attribute `minecraft:generic.max_health`.
- `twilight_lib:mining_penalty`: (TwilightLib) Controls whether the player is subject to underwater and flight mining speed penalties. 
  - **Value <= 0.0**: Penalties are removed (Fast mining).
  - **Value > 0.0**: Penalties are applied (Slow mining).

---

## Attribute Modifiers
Used in both [[Actions]] and [[Traits]] to modify player stats.

- `id`: (String) The modifier's identity. A trait uses its own `id`; an action needs one, and applying the same `id` again replaces the modifier.
- `attribute`: (String) The attribute's full registry ID, e.g. `minecraft:generic.luck` or `creraces:ability_power`. When Apothic Attributes is installed, CreRaces attributes it replaces (crit rate, ability haste, ...) use Apothic's.
- `value`: ([[Scaling]]) Amount to modify. Default: `0`.
- `operation`: `add_value`, `add_multiplied_base`, `add_multiplied_total`, the same on both game versions. Default: `add_value`. `set`, `at_least` and `at_most` instead make `value` the attribute's value, its lowest or its highest, after everything else that changes it.
- **As a trait**: re-evaluated every second, so scaling values stay current, and present only while `condition` holds.
- **As an action**: applied once, on the caster by default (`entity`). With `keep_while` ([[Conditions]], players only) the value is re-evaluated every second and the modifier removes itself once the condition fails. `creraces:remove_modifier` takes it off by `id`.

---
*For attribute-based math, see [[Scaling]].*

---
## Apothic Attributes Routing Table

`creraces:` attributes that redirect to Apothic's when it is loaded:

- `creraces:crit_rate` → `crit_chance`
- `creraces:ability_haste` → `cooldown_reduction` (1.21.1 only; 1.20.1 has no equivalent)
- `creraces:crit_damage`, `creraces:healing_received`, `creraces:armor_pierce`, `creraces:armor_shred` → the same name

All others keep their `creraces:` version.

Apothic's own attributes can be used directly, e.g. `attributeslib:life_steal`. The 1.20.1 namespace `attributeslib` works on both versions.

---
## Race JSON Base Stats

These set the player's stats once, when the race is selected. Use `attribute_modifier` traits for bonuses that change.

- `creraces:base_ap`: (Int) Starting ability power. Default: `0`. Seeds `creraces:ability_power`.
- `creraces:base_ad`: (Int) Starting attack damage stat. Default: `0`. Each point adds 0.2% attack damage (`RACIAL_AD_MULTIPLIER`).
- `creraces:base_ah`: (Int) Starting ability haste. Default: `0`. Seeds `creraces:ability_haste`.
- `creraces:base_cr`: (Int) Starting crit rate. Default: `5`. Seeds `creraces:crit_rate`.

---
## Global Mana Scaling

`creraces:max_mana` gains a flat bonus of `AP * 0.3`, which JSON can't change.

`creraces:healing_received` defaults to `1.0`. Grievous Wounds sets it to `0.6`.
