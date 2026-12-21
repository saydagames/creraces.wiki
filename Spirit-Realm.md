# Spirit Realm

The Spirit Realm is a state on a player, not a separate dimension.

> [!NOTE]
> All dimensional states follow the global [[Engine Formatting Standards|Home]].

---

## Presence vs. Identity

- **Presence** (flag `in_spirit_realm`): True while the player is in the Spirit Realm. Mobs carry it as the `creraces:in_spirit_realm` tag.
- **Identity** (flag `spirit`): A spirit is a player whose race sets `creraces:is_spirit`, or who has the `spirit` flag. Mobs are spirits when tagged `creraces:spirit`. A spirit stays a spirit outside the realm, and a non-spirit inside the realm stays what it is.

Both are read with the `creraces:flag` condition and set with `creraces:set_flag`.

### Dimensional Transit
- **Spirits**: Can use **Torii Gates** to enter or leave the dimension at will.
- **Mortals**: Can only enter if a Spirit "guides" them (by being nearby when the gate is used).

---

## Spirit Mechanics

Players in the Spirit Realm get:

| Mechanic | Effect |
| :--- | :--- |
| **Speed Boost** | +30% movement speed |
| **Double Jump** | +1 air jump granted via the `creraces:double_jump` attribute |
| **Slow Fall** | Vertical fall velocity is capped at `-0.4` per tick; fall damage is continuously reset |

> [!NOTE]
> Double jump has a configurable cooldown (`DOUBLE_JUMP_COOLDOWN_TICKS`, default `10` ticks) before it can be used again.

---

## The Barrier

Creatures on different sides can't hurt or target each other. A player is on the realm's side while in it; a mob is when tagged `creraces:in_spirit_realm` or `creraces:spirit`. Damage types in the `creraces:crosses_spirit_realm` tag (`minecraft:magic` and `minecraft:indirect_magic` by default) still cross.

---

## Conditions

- `creraces:spirit_moon`: (Boolean) True during the 9th-night convergence. See [[World-States]].
- `creraces:flag` with `"flag": "spirit"`: True if the player is a spirit by race or by flag, inside the realm or not.
- `creraces:flag` with `"flag": "in_spirit_realm"`: True while the player is in the realm.
- `creraces:possessing` / `creraces:possessed`: True for a spirit inside a body, and for that body.

---

## Possession

A spirit can take over a creature or another player with `creraces:possess`. Its view moves into the body, as a spectator's does, and it is kept inside unseen, out of the spirit realm and in the normal world. A mob body is moved by the spirit's own game, as a ridden horse is, and checked by the server. It walks like a player at its own pace: it faces where the spirit looks, strafes, sneaks slowly and sprints 30% faster (flyers rise and sink with the view, jump and sneak; walkers paddle up and sink in water). Slimes still hop and swimmers swim through their own move control. Its fall damage, and Pehkui size, work as for the body; a spirit inside takes the body's reach. It looks where the spirit looks and attacks with its own strength (a player body with a bare hand); a player body also sneaks with the spirit. While inside, the spirit can't be hurt or push anything, and its HUD shows the body's health in place of hunger. The body's own AI stops and a possessed player can't act or use their abilities. Riders stay on the body but don't steer it. Holding a mob can cost an upkeep every tick, more for a healthier body and most for a boss (`#creraces:bosses`, which takes in the `c:bosses` and `forge:bosses` tags); running out loses the hold.

It ends when the spirit leaves (`creraces:end_possession`; the Possess ability does this when cast again), when either side dies, logs out or changes dimension, through an exorcism (`end_possession` with `reveal_spirit`), or when a possessed player struggles free (pressing jump while a sweeping marker is in the green zone; see `escape` on `creraces:possess`), which reveals the spirit as an exorcism does. An exorcised spirit is left in the normal world; any other ending sends it back into the spirit realm. Creatures in `#creraces:unpossessable` (the dragon, the wither, the warden, the elder guardian and armor stands) can't be taken; `POSSESS_PLAYERS` turns player possession off and `POSSESSION_ENABLED` all possession.

---

## Torii Bell Variants

### Normal Torii Bell (`creraces:torii_bell`)
- **Spirit race or Spirit Moon active**: Toggles the player into or out of the Spirit Realm.
- **Otherwise**: Bell does not ring; shows the `block.creraces.torii_bell.silent` action-bar message.

### Weathered Torii Bell (`creraces:torii_bell_weathered`)
Only a **Kitsune** player in the **Overworld** can activate this variant.

1. On right-click, the block checks for a surrounding pattern of **11 `creraces:weathered_red_stripped_oak_log`** blocks at fixed offsets relative to the bell position.
2. Two orientations are accepted: **North/South** and **East/West**.
3. If the pattern is found, the `creraces:torii_gate` NBT structure is placed at the computed origin with the appropriate rotation, then the weathered bell is immediately replaced in-world with a normal Torii Bell.
4. If the pattern is missing, the `block.creraces.torii_bell.pattern_missing` message is shown. Non-Kitsune players (or Kitsune outside the Overworld) receive `block.creraces.torii_bell.weathered_silent` and the bell does not ring.

> [!NOTE]

---

## Spirit Flame

Non-spirit viewers see a soul fire flame on nearby spirits. Toggle with gamerule `spiritFlameVisible` (default: `true`).
