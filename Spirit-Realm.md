# Spirit Realm

The **Spirit Realm** is a logical overlay in the CreRaces engine. It is not a separate dimension, but a state that modifies perception and world-effects.

> [!NOTE]
> All dimensional states follow the global [[Engine Formatting Standards|Home]].

---

## 1. Presence vs. Identity

The engine tracks if a player **is** a spirit separately from whether they are currently **in** the spirit realm.

- **Presence** (flag `in_spirit_realm`): True while the player is in the Spirit Realm. Mobs carry it as the `creraces:in_spirit_realm` tag.
- **Identity** (flag `spirit`): A spirit is a player whose race sets `creraces:is_spirit`, or who has the `spirit` flag. Mobs are spirits when tagged `creraces:spirit`. A spirit stays a spirit outside the realm, and a non-spirit inside the realm stays what it is.

Both are read with the `creraces:flag` condition and set with `creraces:set_flag`.

### Dimensional Transit
- **Spirits**: Can use **Torii Gates** to enter or leave the dimension at will.
- **Mortals**: Can only enter if a Spirit "guides" them (by being nearby when the gate is used).

---

## 2. Spirit Mechanics

Players who are **in the Spirit Realm** automatically receive the following passive buffs via `SpiritMobilityHandler`:

| Mechanic | Effect |
| :--- | :--- |
| **Speed Boost** | +30% movement speed (`MULTIPLY_TOTAL` modifier on `generic.movement_speed`) |
| **Double Jump** | +1 air jump granted via the `creraces:double_jump` attribute |
| **Slow Fall** | Vertical fall velocity is capped at `-0.4` per tick; fall damage is continuously reset |

> [!NOTE]
> Double jump has a configurable cooldown (`DOUBLE_JUMP_COOLDOWN_TICKS`, default `10` ticks) before it can be used again.

---

## 3. The Spirit Moon Cycle

The Spirit Realm uses a **9-Day Lunar Cycle** (independent of the standard 8-day moon).

- **Convergence**: Occurs on the **9th Day** at **Night**.
- **Global State**: `creraces:spirit_moon` becomes true, triggering world-effects and ability scaling.

---

## 4. Conditions

- `creraces:spirit_moon`: (Boolean) True during the 9th-night convergence. See [[World-States]].
- `creraces:flag` with `"flag": "spirit"`: True if the player is a spirit by race or by flag, inside the realm or not.
- `creraces:flag` with `"flag": "in_spirit_realm"`: True while the player is in the realm.

---

## 5. Torii Bell Variants

Two block variants exist.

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
> Projectile hits on either variant invoke the vanilla bell-ring animation only; no spirit-realm logic is triggered by projectiles.

---

## 6. Client Visual Effects

The following effects are active client-side whenever `isInSpiritRealm()` is true.

| Effect | Detail |
| :--- | :--- |
| **Screen Tint** | A full-screen blue overlay (~13% alpha) is drawn over the HUD every frame. |
| **Anchor Moon** | The vanilla moon is redrawn at 50% opacity following the normal orbital path. |
| **Spirit Moon** | A second cyan moon using `creraces:textures/environment/moon_phases.png`. Orbits the Anchor Moon's celestial position with a radius of 25 sky-plane units. |
| **Convergence Alignment** | The Spirit Moon aligns with the Anchor Moon at tick 210,000 within each 216,000-tick cycle (9 Minecraft days) — the Night 9 convergence peak. |

Both moons use the standard 4×2 moon-phase UV grid, so they display the current vanilla moon phase.

### Spirit Flame (observer-side)

Non-spirit viewers see a **soul fire flame** particle each tick at the mid-body of any spirit entity nearby. This gives outside players a visual marker for where spirits are without breaking the spirit's own invisibility.

- Toggle with gamerule `spiritFlameVisible` (default: `true`).
- Disabled automatically for viewers who are themselves in the spirit realm (they see spirit entities normally).

---
*For logic tests using these states, see [[Conditions]].*
