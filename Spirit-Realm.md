# Spirit Realm

The **Spirit Realm** is a logical overlay in the CreRaces engine. It is not a separate dimension, but a state that modifies perception and world-effects.

> [!NOTE]
> All dimensional states follow the global [[Engine Formatting Standards|Home]].

---

## 1. Presence vs. Identity

The engine tracks if a player **is** a spirit separately from whether they are currently **in** the spirit realm.

- **Presence** (`creraces:spirit`): Returns true if the player is currently in the Spirit Realm.
- **Identity** (`is_spirit`): A passive flag that defines the player as a spirit race.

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
- **Global State**: `creraces:is_spirit_moon` becomes true, triggering world-effects and ability scaling.

---

## 4. Conditions

- `creraces:is_spirit_moon`: (Boolean) True during the 9th-night convergence. See [[World-States]].
- `creraces:entity_data`: (`key: is_spirit`) Returns `1.0` if the entity is a spirit-identity race (physiological flag, not realm presence).
- `creraces:is_spirit`: (Boolean, `value` default `true`) True if the player belongs to a spirit-identity race. Evaluates `vars.isSpirit()` — the physiological identity flag. This is distinct from `creraces:spirit`, which checks realm presence (`isInSpiritRealm()`).

---

## 5. Torii Bell Variants

Two block variants exist. Both use `ToriiBellBlockEntity` and extend `BellBlock`.

### Normal Torii Bell (`creraces:torii_bell`)
- **Spirit race or Spirit Moon active**: Calls `toggleSpiritRealm()`, flipping the player's `isInSpiritRealm` flag and resyncing all trackers via `BoundaryHandler`.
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
| **Screen Tint** | A full-screen blue overlay (`0x2240BFFF`, ~13% alpha) is drawn over the HUD every frame via `SpiritRealmRenderer.renderScreenTint`. |
| **Anchor Moon** | The vanilla moon is redrawn at **50% opacity** (white tint, `MOON_ALPHA = 0.5f`) using the standard `minecraft:textures/environment/moon_phases.png` atlas, following the normal orbital path. |
| **Spirit Moon** | A second moon rendered in cyan (`RGBA 0.4, 1.0, 0.9, 0.5`) using `creraces:textures/environment/moon_phases.png`. It orbits the Anchor Moon's celestial position with a radius of **25 units** on the sky plane. |
| **Convergence Alignment** | The Spirit Moon aligns directly with the Anchor Moon at tick **210,000** within each 216,000-tick cycle (9 Minecraft days), corresponding to the Night 9 convergence peak. |

Both moons use the standard 4×2 moon-phase UV grid, so they display the current vanilla moon phase.

---
*For logic tests using these states, see [[Conditions]].*
