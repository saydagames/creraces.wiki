# World States

World states are conditions shared by every player in a dimension.

---

## The Spirit Moon

The Spirit Moon happens every 9th night.

- **Nights**: Day 9, 18, 27, and so on.
- **Night Window**: Ticks `12500` (Dusk) through `23500` (Sunrise) within that day.
- **Condition**: Use `creraces:spirit_moon` to check for this state.

### JSON Example

```json
{
  "id": "moon_strength",
  "type": "creraces:attribute_modifier",
  "attribute": "minecraft:generic.attack_damage",
  "value": { "base": 5.0 },
  "condition": {
    "type": "creraces:spirit_moon"
  }
}
```

---

## Player States (`state:`)

Per-player numbers stored under a namespaced ID. Any ability or trait can read and write them.

States default to `0`. Setting one to `0` deletes it.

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
| Player logout | Saved | Saved |
| Player death | **Cleared** | **Survive** |
| Race reset | **Cleared** | **Cleared** |

`persistent: true` on a `creraces:modify_value` action makes a state persistent.

### JSON Reference

For the full JSON field listing for reading and writing states, see:
- **[[Scaling]]** — `state:` prefix in ScalingValue fields (reading a state as a numeric input to any scaled parameter).
- **[[Actions]]** — `creraces:modify_value` (set/add/multiply a state, mark persistent) and `creraces:toggle_state` (flip a state between two values with transition actions).
- **[[Conditions]]** — `creraces:compare` with a `state:` stat (compare a state value).

---

## Storing a Position

A location fits in three states, for a later teleport or distance check.

### JSON Example: Storing a Position

```json
[
  { "type": "creraces:modify_value", "state": "node_x", "value": { "scales_with": "position(self, x)", "math": "floor" } },
  { "type": "creraces:modify_value", "state": "node_y", "value": { "scales_with": "position(self, y)", "math": "floor" } },
  { "type": "creraces:modify_value", "state": "node_z", "value": { "scales_with": "position(self, z)", "math": "floor" } }
]
```

`position(...)` reads `self`, `target`, `block` (the interacted block) or `look`; see [[Scaling]] and [[Positions]].

### JSON Example: Recalling a Position

```json
{
  "type": "creraces:teleport",
  "position": { "from": "origin", "x": { "base": 0.5, "scales_with": "state:node_x" }, "y": "state:node_y", "z": { "base": 0.5, "scales_with": "state:node_z" } }
}
```
