# Attributes

CreRaces adds a robust set of custom attributes to broaden the RPG mechanics of Minecraft. These attributes are used by [[Scaling]] formulas and [[Traits]] to define race power.

> [!NOTE]
> Attributes follow the global [[Engine Formatting Standards|Home]].

---

## Technical Routing
The engine includes a built-in "Routing" system to ensure compatibility with major attribute libraries (specifically **Apothic Attributes / AttributesLib**).

1.  **Direct Resolution**: If Apothic Attributes is loaded (`attributeslib` on 1.20.1 Forge, `apothic_attributes` on 1.21.1 NeoForge), some CreRaces attributes redirect to its equivalents (e.g. `creraces:crit_rate` -> `crit_chance`). See the [routing table](#apothic-attributes-routing-table).
2.  **Universal Scaling**: This routing ensures that if another mod grants a routed attribute, your CreRaces abilities will benefit from it automatically.
3.  **Range Normalization**: `creraces:crit_rate` and Apothic's 0-1 percentages (`crit_chance`, `cooldown_reduction`, `armor_shred`, `prot_shred`, `life_steal`, `overheal`, `current_hp_damage`, `dodge_chance`) are written 0-100 in JSON (`20` = 20%) and read 0-100 in [[Scaling]].

---

## Attribute Catalog

### RPG Stats (Core)
- `creraces:ability_power`: Increases the effectiveness of magical/special abilities. Range: `0.0 - 1000.0` (Internal).
- `creraces:attack_damage`: Increases physical damage. Each point increases vanilla attack damage by 0.2% (multiplicative) at default config. Range: `0.0 - 1000.0` (Internal).
- `creraces:ability_haste`: Reduces ability cooldowns by this percentage, capped by the `ABILITY_HASTE_CAP` config (default `40.0`). Range: `0.0 - 100.0` (Internal).
- `creraces:crit_rate`: Chance for any hit to crit, written in percent (`25` = 25%). Above 100% a hit can crit again, each extra crit adding 85% of the previous bonus.
- `creraces:crit_damage`: Damage multiplier of a crit. Default: `1.5` (150%). Vanilla jump crits deal at least this much.

Damage types in `#creraces:cannot_critically_strike` never crit (default: `#minecraft:bypasses_invulnerability`). The crit system is adapted from Apothic Attributes by Shadows_of_Fire (MIT License).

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
- `minecraft:generic.armor_toughness`: Vanilla armor toughness. Reduces the effectiveness of high-damage attacks against armor.

### Special
- `creraces:double_jump`: Internally tracks available multi-jump counts.

### Other Attributes
For current health in a [[Scaling]] value use `resource:health`; maximum health is the vanilla attribute `minecraft:generic.max_health`.
- `twilight_lib:mining_penalty`: (TwilightLib) Controls whether the player is subject to underwater and flight mining speed penalties. 
  - **Value <= 0.0**: Penalties are removed (Fast mining).
  - **Value > 0.0**: Penalties are applied (Slow mining).
  - Standard for aquatic and flying races.

---

## Namespaces & Resolution
When referencing attributes in JSON, the engine follows these rules:

- **Full IDs**: Use `namespace:path` (e.g., `minecraft:generic.luck`).
- **Defaulting**: If no namespace is provided, the engine assumes `minecraft:`.

---
## Attribute Modifiers
Used in both [[Actions]] and [[Traits]] to modify player stats.

- `id`: (String) The modifier's identity. A trait uses its own `id`; an action needs one, and applying the same `id` again replaces the modifier.
- `attribute`: (String) The attribute's full registry ID, e.g. `minecraft:generic.luck` or `creraces:ability_power`. When Apothic Attributes is installed, CreRaces attributes it replaces (crit rate, ability haste, ...) use Apothic's.
- `value`: ([[Scaling]]) Amount to modify. Default: `0`.
- `operation`: `add_value`, `add_multiplied_base`, `add_multiplied_total`, the same on both game versions. Default: `add_value`.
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

All others keep their `creraces:` version. Apothic applies crits and healing received itself (CreRaces' own crit roll then stays off), while CreRaces' damage formula reads the redirected armor pierce and shred. Effects that change CreRaces' own `healing_received` (Grievous Wounds) still apply alongside Apothic's.

Apothic's own attributes can be used directly, e.g. `attributeslib:life_steal`. The 1.20.1 namespace `attributeslib` works on both versions.

---
## Race JSON Base Stats

These race JSON fields initialize the player's RPG stat variables the moment a race is selected. Unlike `attribute_modifier` traits, they write once to stored player variables; `eikiJudgment` then translates those variables into actual attribute modifiers.

- `creraces:base_ap`: (Int) Starting ability power. Default: `0`. Seeds `creraces:ability_power`.
- `creraces:base_ad`: (Int) Starting attack damage stat. Default: `0`. Seeds `creraces:attack_damage`; applied to vanilla `minecraft:generic.attack_damage` as a `MULTIPLY_TOTAL` modifier scaled by the `RACIAL_AD_MULTIPLIER` config value (default 0.2% per point).
- `creraces:base_ah`: (Int) Starting ability haste. Default: `0`. Seeds `creraces:ability_haste`.
- `creraces:base_cr`: (Int) Starting crit rate. Default: `0`. Seeds `creraces:crit_rate`.

> [!NOTE]
> These fields are one-time initialization seeds applied on race selection, not perpetual bonuses. Use `attribute_modifier` traits for ongoing stat grants.

---
## Global Mana Scaling

`creraces:max_mana` automatically receives a flat bonus equal to `AP * 0.3` (30% of the player's current ability power). This bonus is applied by `eikiJudgment` on every attribute sync and is an engine-level behavior — it cannot be removed or overridden via JSON.

`creraces:healing_received` has a **default value of `1.0`** (100% — normal healing). Values below 1.0 reduce incoming healing; values above 1.0 amplify it. The Grievous Wounds effect sets it to `0.6` (40% reduction).

