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

## Conditions

- `creraces:spirit_moon`: (Boolean) True during the 9th-night convergence. See [[World-States]].
- `creraces:flag` with `"flag": "spirit"`: True if the player is a spirit by race or by flag, inside the realm or not.
- `creraces:flag` with `"flag": "in_spirit_realm"`: True while the player is in the realm.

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
