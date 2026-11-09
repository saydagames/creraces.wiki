# Damage Types

While Minecraft handles the registry and JSON structure for damage types, the CreRaces engine provides specific hooks for **dynamic scaling** and **specialized resistance logic** via custom damage tags and source-attribution.

---

## Engine-Specific Tags

The engine uses standard Minecraft damage tags to categorize sources for specialized trait logic. To integrate a new damage type into the resistance systems, add it to these tags in `data/creraces/tags/damage_type/`:

| Tag | Purpose |
| :--- | :--- |
| `#creraces:is_physical` | Interacts with **Physical Protection** and armor-based formulas. |
| `#creraces:is_magic` | Interacts with **Magic Resistance** and magic-shielding traits. |
| `#creraces:is_true` | **Bypasses** all engine-evaluated defenses (armor, MR, shields). |

### `#creraces:is_physical` members
```
#minecraft:is_projectile, #minecraft:is_explosion, #minecraft:is_fall
minecraft:player_attack, minecraft:mob_attack, minecraft:arrow
minecraft:mob_projectile, minecraft:trident, minecraft:thrown
minecraft:cactus, minecraft:falling_block, minecraft:falling_anvil
minecraft:falling_stalactite, minecraft:sting, minecraft:fly_into_wall
minecraft:explosion, minecraft:player_explosion, minecraft:fireworks
minecraft:bad_respawn_point, minecraft:sweet_berry_bush
minecraft:stalagmite, creraces:feather, creraces:bleeding
```

### `#creraces:is_magic` members
```
#minecraft:is_fire, minecraft:magic, minecraft:indirect_magic
minecraft:thorns, minecraft:dragon_breath, minecraft:fireball
minecraft:unattributed_fireball, minecraft:wither_skull
minecraft:lightning_bolt
```

### `#creraces:is_true` members
```
#minecraft:bypasses_armor, #minecraft:bypasses_enchantments
minecraft:out_of_world, minecraft:generic_kill, minecraft:starve
minecraft:wither, minecraft:drown, minecraft:freeze
minecraft:outside_border, minecraft:dry_out, minecraft:cramming
minecraft:in_wall, minecraft:generic, minecraft:sonic_boom
creraces:ratvenom, creraces:boiling
```

### `minecraft:no_knockback` (vanilla tag)
The engine also references `minecraft:no_knockback` to suppress knockback on certain damage types. This is a standard vanilla tag — add damage types to it in your datapack to prevent knockback.

---

## Persistent Source Attribution

The engine extends combat by allowing effects (like `Ratvenom`) to "remember" who applied them even after a projectile or initial attack is gone. This enables **Ability Power (AP)** or **Attack Damage (AD)** scaling to be applied dynamically on every tick of an effect.

### NBT Attribution
When applying custom effects in Java, ensure you store the attacker's UUID in the victim's data under `creraces:source`.
- **Scaling**: This allows the ticking logic to dynamically calculate damage based on the *attacker's* current stats.
- **Death Messages**: Ensures that when a player dies to a periodic effect, they see the `<id>.player` variant of the death message for proper credit.

---

## Usage in Actions

Custom damage types are referenced by their registry ID in the `creraces:damage` action:

```json
{
  "type": "creraces:damage",
  "amount": { "base": 5.0, "scales_with": "creraces:ability_power" },
  "damage_type": "creraces:boiling"
}
```

---
*For damage-related logic, see [[Actions]].*

---

## Race-Level Damage Immunity

A race can declare hard immunities in the top-level `creraces:immune_to_damage` array. The engine zeroes the incoming damage **before** any trait `modifyDamageTaken` callbacks run, so it cannot be overridden by trait scaling.

```json
"creraces:immune_to_damage": [
  "minecraft:fall",
  "creraces:ratvenom"
]
```

Each entry is matched against both the full namespaced registry ID (`minecraft:fall`) and the bare path segment (`fall`), so either form is accepted. This field lives at the **root level** of the race JSON alongside `creraces:name`, `creraces:traits`, etc.

