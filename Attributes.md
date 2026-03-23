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
- `creraces:ability_power`: (Attribute) Increases the effectiveness of magical/special abilities. Shortcuts: `creraces:ap`.
- `creraces:attack_damage`: (Attribute) Increases physical damage. Each point increases vanilla attack damage by 1% (multiplicative). Shortcuts: `creraces:ad`.
- `creraces:ability_haste`: (Attribute) Reduces ability cooldowns. Internal cap: `40.0`.
- `creraces:crit_rate`: (Attribute) Chance for critical strikes/effects. Shortcuts: `creraces:crit`.

### Resources
Manage the capacity of racial resource bars.
- `creraces:max_mana`: (Attribute) Maximum mana capacity.
- `creraces:max_energy`: (Attribute) Maximum energy capacity.
- `creraces:max_rage`: (Attribute) Maximum rage capacity.
- `creraces:max_grit`: (Attribute) Maximum grit capacity.

### Regeneration & Decay
Control how quickly resources recover or drain over time.
- `creraces:mana_regeneration`: (Attribute) Flat mana regained per second.
- `creraces:energy_regeneration`: (Attribute) Flat energy regained per second.
- `creraces:rage_decay`: (Attribute) Rate at which rage decreases when out of combat.
- `creraces:grit_decay`: (Attribute) Rate at which grit decreases over time.

### Combat & Vitality
- `creraces:healing_received`: (Attribute) Multiplier for all incoming healing (e.g., 0.6 = 40% reduction).
- `creraces:magic_resist`: (Attribute) Flat value that reduces incoming magical damage.
- `creraces:armor_pierce`: (Attribute) Flat value that bypasses a portion of target armor.
- `creraces:magic_pierce`: (Attribute) Flat value that bypasses a portion of target magic resistance.
- `creraces:armor_shred`: (Attribute) Percentage reduction applied to the target's total armor.
- `creraces:armor_penetration`: (Attribute) Percentage reduction applied to the target's total armor.
- `creraces:magic_shred`: (Attribute) Percentage reduction applied to the target's magic resistance.

### Special
- `creraces:double_jump`: (Attribute) Internally tracks available multi-jump counts.

### Entity Keywords
These are non-attribute values resolved directly from the entity state:
- `creraces:health`: Resolves to the entity's current health.
- `creraces:max_health`: Resolves to the entity's maximum health.

---

## Namespaces & Resolution
When referencing attributes in JSON, the engine follows these rules:

- **Full IDs**: Use `namespace:path` (e.g., `minecraft:generic.luck`).
- **Defaulting**: If no namespace is provided, the engine assumes `minecraft:`.

