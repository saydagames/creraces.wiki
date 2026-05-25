# World States

**World States** are synchronized global conditions that affect the entire world simultaneously. Unlike player-specific variables, these states are consistent for all players in the same dimension.

---

## 1. Logic & Behavior

World states provide a reliable way to trigger events that should happen for everyone at the same time.

- **Global Consistency**: A condition like `creraces:is_spirit_moon` will always return the same value for every player on the server.
- **Zero Overhead**: These states do not occupy data slots on the player; they are calculated by the world itself.

---

## 2. The Spirit Moon

The **Spirit Moon** is a recurring celestial event used primarily by Spirit races. It occurs every **9th Night** of the world's life.

- **Occurrence**: Every 9th night (Night of Day 9, 18, 27, etc.).
- **Night Window**: Ticks `12500` (Dusk) through `23500` (Sunrise) within that day.
- **Condition**: Use `creraces:is_spirit_moon` to check for this state.

### JSON Example
This example shows a trait that only activates during the Spirit Moon:

```json
{
  "id": "moon_strength",
  "type": "creraces:attribute_modifier",
  "attribute": "minecraft:generic.attack_damage",
  "value": { "base": 5.0 },
  "operation": "addition",
  "condition": {
    "type": "creraces:is_spirit_moon"
  }
}
```

---
*For dimensional transit and spirit logic, see [[Spirit-Realm]].*
