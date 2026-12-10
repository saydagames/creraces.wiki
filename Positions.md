# Positions

Every action and condition that works at a place reads it from a `position` object: block actions, `is_block`, particles, sounds, summons, `teleport`, `aoe` and friends.

> [!NOTE]
> Positions follow the global [[Engine Formatting Standards|Home]].

---

## Format

```json
"position": { "from": "block", "x": 0.5, "y": 1, "z": 0.5 }
```

| Field | Type | Description |
| :--- | :--- | :--- |
| `from` | String | Where to measure from (below). Default: `self`. |
| `x` / `y` / `z` | [[Scaling]] | Added to the source. Default: `0`. |
| `forward` | [[Scaling]] | Blocks along the caster's horizontal facing. Default: `0`. |
| `right` | [[Scaling]] | Blocks to the caster's right; negative goes left. Default: `0`. |
| `range` | [[Scaling]] | `look` and `aim` only: how far to look. Default: `10`. |
| `adjacent` | Boolean | `look` only: the air block on the face that was hit instead of the block itself. Default: `false`. |
| `math` | String | Rounding when the result is used as a block: `floor`, `round`, `ceil`. Default: `floor`. |

## Sources

| `from` | Meaning |
| :--- | :--- |
| `self` | The caster's feet. |
| `eyes` | The caster's eyes. |
| `target` | The target's feet. Missing without a target. |
| `block` | The interacted block: the block a `block_interaction` or `block_place` trait fired on, or in an ability the block in front of the face the player looks at. |
| `look` | The block under the caster's crosshair, within `range`. Missing when nothing is in sight. |
| `aim` | The exact spot under the crosshair, within `range`: the feet of the first creature in the way, else the point on the block that was hit (grass and flowers let it through), else the end of the range. Never missing. |
| `origin` | `0, 0, 0`, so `x` / `y` / `z` are absolute coordinates, e.g. `"x": "state:node_x"`. |
| `spawn` | The world's spawn point. |

While a clone (`summon_clones`) repeats a cast, `self`, `eyes`, `look`, `aim`, `forward` and `right` measure from the clone.

Entities resolve to their exact position; blocks to their corner coordinates, so add `0.5` for a block's centre. A position that can't be found (no target, nothing in sight) fails the action.

Each action documents its own default, usually `self`; `spawn_particles` and `play_sound` default to the target (or the caster), and `interact_block` to `block`.

To read a coordinate as a number, use `position(from, axis)` in a [[Scaling]] value.

---
*See [[Actions]] and [[Conditions]] for where positions are used.*
