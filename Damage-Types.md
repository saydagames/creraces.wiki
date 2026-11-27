# Damage Types

Damage types are vanilla JSON. CreRaces adds the tags below.

---

## Engine-Specific Tags

To make a damage type count for resistances, add it to one of these tags in `data/creraces/tags/damage_type/`:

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
minecraft:lightning_bolt, creraces:ambush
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

### `creraces:ambush`
Magic damage that ignores the victim's hit cooldown, so it brings its own knockback and hurt flash even right after a hit.

### `#creraces:smelts_loot`
A mob killed by damage in this tag drops its loot cooked, as if it had died on fire. Members: `creraces:boiling`.

### `minecraft:no_knockback` (vanilla tag)
Damage types in this tag cause no knockback.

---

## Persistent Source Attribution

Effects like Rat Venom credit their damage to whoever applied them, and scale with that entity's current stats. `apply_effect` records this for you.

### NBT Attribution
From Java, store the attacker's UUID in the victim's persistent data under `creraces:source`.
- A player killed by the effect gets the `<id>.player` death message.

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

## Race-Level Damage Immunity

A race's `creraces:immune_to_damage` list blocks those damage types outright, before any trait multipliers.

```json
"creraces:immune_to_damage": [
  "minecraft:fall",
  "creraces:ratvenom"
]
```

Entries can be `minecraft:fall` or just `fall`.
