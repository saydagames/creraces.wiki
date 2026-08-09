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

---

## 3. Player-Persistent States (`state:`)

Player-persistent states are per-player numeric variables (`double`) stored by a namespaced resource location. They are distinct from named race resources (mana, energy, etc.) and from world states: they live on the individual player and can be written and read by any ability or trait using standard action and condition types.

State values default to `0.0` when not set. A value of exactly `0.0` is automatically omitted from the internal map, so setting a state to `0.0` is equivalent to deleting it.

### Naming and Namespacing

Any namespaced ID is a valid state key. Bare keys without a colon default to the `creraces:` namespace.

| Reference form | Resolves to |
| :--- | :--- |
| `"state:my_flag"` | `creraces:my_flag` |
| `"state:mymod:my_flag"` | `mymod:my_flag` |
| `"state:self"` | The ability ID occupying the current slot (ability context only) |

### Lifecycle

| Event | Non-persistent states | Persistent states (`persistent: true`) |
| :--- | :--- | :--- |
| Player logout | Saved (all states serialized unconditionally) | Saved |
| Player death | **Cleared** | **Survive** |
| Race reset | **Cleared** | **Cleared** |

`persistent: true` on a `creraces:modify_value` action flags the state ID so it survives `resetOnDeath`. Race reset (`fantasySealReset`) always clears every state variable on the player, including those marked persistent. There is no way to retain a state across a race change.

### JSON Reference

For the full JSON field listing for reading and writing states, see:
- **[[Scaling]]** — `state:` prefix in ScalingValue fields (reading a state as a numeric input to any scaled parameter).
- **[[Actions]]** — `creraces:modify_value` (set/add/multiply a state, capture coordinates, mark persistent) and `creraces:toggle_state` (flip a state between two values with transition actions).
- **[[Conditions]]** — `creraces:state_equals` / `creraces:state` (compare a state value) and `creraces:resource_level` with `resource: "state:<key>"`.

---

## 4. Coordinate Node Pattern (`state_x` / `state_y` / `state_z`)

A common race design pattern stores a world position across three separate state variables by using `creraces:modify_value` with a positional `mode`. This is the **coordinate node pattern**, used for abilities that need to remember a location for a later teleport or distance check.

```json
[
  { "type": "creraces:modify_value", "resource": "state:node_x", "mode": "BLOCK_X", "operation": "set" },
  { "type": "creraces:modify_value", "resource": "state:node_y", "mode": "BLOCK_Y", "operation": "set" },
  { "type": "creraces:modify_value", "resource": "state:node_z", "mode": "BLOCK_Z", "operation": "set" }
]
```

To recall the position, pass each state as a `ScalingValue` to a `creraces:teleport` action:

```json
{
  "type": "creraces:teleport",
  "x": "state:node_x",
  "y": "state:node_y",
  "z": "state:node_z"
}
```

#### Available `mode` values for coordinate capture

| `mode` | Stored value |
| :--- | :--- |
| `"STATIC"` | The `value` field (default, no coordinate capture) |
| `"POS_X"` / `"POS_Y"` / `"POS_Z"` | Player's precise sub-block position + `offset_x/y/z` |
| `"BLOCK_X"` / `"BLOCK_Y"` / `"BLOCK_Z"` | Player's block-grid position + `offset_x/y/z` (integer) |
| `"TARGET_X"` / `"TARGET_Y"` / `"TARGET_Z"` | Target entity's precise position + `offset_x/y/z` |
| `"TARGET_BLOCK_X"` / `"TARGET_BLOCK_Y"` / `"TARGET_BLOCK_Z"` | Block targeted by the player's look-ray (or `interact_pos`) + `offset_x/y/z` |

`offset_x`, `offset_y`, and `offset_z` are [[Scaling]] fields, all defaulting to `0.0`.
