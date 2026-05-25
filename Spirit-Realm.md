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

Players who are in the Spirit Realm (or are spirit-identity players) automatically receive the following passive buffs via `SpiritMobilityHandler`:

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
- `creraces:entity_data`: (Key: `spirit`) Returns `1.0` if the player is a spirit race.

---
*For logic tests using these states, see [[Conditions]].*
