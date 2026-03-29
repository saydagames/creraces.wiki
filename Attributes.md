# Attributes

CreRaces adds a robust set of custom attributes to broaden the RPG mechanics of Minecraft. These attributes are used by [[Scaling]] formulas and [[Traits]] to define race power.

> [!NOTE]
> Attributes follow the global [[Engine Formatting Standards|Home]].

---

## Technical Routing
The engine includes a built-in "Routing" system to ensure compatibility with major attribute libraries (specifically **Apothic Attributes / AttributesLib**).

1.  **Direct Resolution**: If `attributeslib` is loaded, CreRaces attributes automatically redirect to their equivalents in that library (e.g., `creraces:crit_rate` -> `attributeslib:crit_chance`).
2.  **Universal Scaling**: This routing ensures that if another mod grants a routed attribute, your CreRaces abilities will benefit from it automatically.
3.  **Range Normalization**: The engine detects if an attribute uses a 0.0-1.0 range (common in libraries) or a 0-100 range and normalizes it for [[Scaling]] formulas.
4.  **Global Mana Scaling**: By default, players gain `0.3` Max Mana for every `1.0` Ability Power.

---

## Attribute Catalog

### RPG Stats (Core)
- `creraces:ability_power`: Increases the effectiveness of magical/special abilities. Shortcuts: `creraces:ap`. Range: `0.0 - 100.0` (Internal).
- `creraces:attack_damage`: Increases physical damage. Each point increases vanilla attack damage by 1% (multiplicative). Shortcuts: `creraces:ad`. Range: `0.0 - 100.0` (Internal).
- `creraces:ability_haste`: Reduces ability cooldowns. Configurable cap: `40.0`. Range: `0.0 - 10.0` (Internal).
- `creraces:crit_rate`: Chance for critical strikes/effects. Shortcuts: `creraces:crit`. Range: `0.0 - 10.0` (Internal).

### Resources
- `creraces:max_mana`: Maximum mana capacity. Default: `500.0`.
  - *Passive Scaling*: Players automatically gain `0.3` Max Mana for every `1.0` Ability Power.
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

### Entity Keywords
These are non-attribute values resolved directly from the entity state:
- `creraces:health`: Resolves to the entity's current health.
- `creraces:max_health`: Resolves to the entity's maximum health.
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

- `attribute`: (String) Registry ID (e.g. `minecraft:generic.luck`) or alias (e.g. `hp`, `ad`, `speed`, `ap`, `crit`, `luck`, `armor`).
- `value`: ([[Scaling]]) Amount to modify.
- `operation`: `ADDITION`, `MULTIPLY_BASE`, `MULTIPLY_TOTAL`.
- `method`: (String) Optional. `ADD` (default) or `REMOVE`. Use `REMOVE` to actively strip a modifier by its ID.
- `managed`: (Boolean) Optional. If `true`, the modifier periodically re-syncs its [[Scaling]] value every `interval`.
- `condition`: ([[Conditions]]) Optional. If `managed` is true, this is a **Lifecycle Check** (it auto-purges if false). If `managed` is false, it's a **Gate** (checked only once on application).
- `interval`: (Int) Optional. Ticks between sync/lifecycle checks. Default: `20`.

---
*For attribute-based math, see [[Scaling]].*

