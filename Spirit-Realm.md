# Spirit Realm

The Spirit Realm is a state on a player, not a separate dimension.

---

## Flags

- `in_spirit_realm`: The player is in the realm. Mobs carry it as the `creraces:in_spirit_realm` tag.
- `spirit`: A spirit, inside the realm or not: a race with `creraces:is_spirit`, a player with the flag, or a mob tagged `creraces:spirit`.

Both are read with the `creraces:flag` condition (or `flag:` in [[Scaling]]) and set with `creraces:set_flag` ([[Actions]]). Turning `in_spirit_realm` on records the player's position as their return point. Players in the realm move 30% faster, get an extra air jump (`creraces:double_jump`) and fall slowly, without fall damage.

---

## The Barrier

Creatures on different sides can't hurt or target each other. A player is on the realm's side while in it; a mob is when tagged `creraces:in_spirit_realm` or `creraces:spirit`. Damage types in `#creraces:crosses_spirit_realm` (`minecraft:magic` and `minecraft:indirect_magic` by default) still cross.

---

## Possession

`creraces:possess` and `creraces:end_possession` ([[Actions]]) start and end a possession; the `creraces:possessing` and `creraces:possessed` [[Conditions]] check for one. It also ends when either side dies, logs out or changes dimension.

- `#creraces:unpossessable`: Creatures that can't be taken. Default: the ender dragon, the wither, the warden, the elder guardian and armor stands.
- `#creraces:bosses`: Bodies whose upkeep is multiplied by the action's `boss_multiplier`. Takes in `c:bosses` and `forge:bosses`.

`POSSESSION_ENABLED` and `POSSESS_PLAYERS` ([[Configuration]]) turn it off.

---

## Other Hooks

- `creraces:spirit_moon` ([[Conditions]]): every 9th night; see [[World-States]].
- The `spiritFlameVisible` gamerule (default `true`) shows non-spirits a flame on nearby spirits.
