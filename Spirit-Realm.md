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

## 2. The Spirit Moon Cycle

The Spirit Realm uses a **9-Day Lunar Cycle** (independent of the standard 8-day moon).

- **Convergence**: Occurs on the **9th Day** at **Night**.
- **Global State**: `creraces:is_spirit_moon` becomes true, triggering world-effects and ability scaling.

---

## 3. Conditions

- `creraces:is_spirit_moon`: (Boolean) True during the 9th-night convergence. See [[World-States]].
- `creraces:entity_data`: (Key: `spirit`) Returns `1.0` if the player is a spirit race.

---
*For logic tests using these states, see [[Conditions]].*
