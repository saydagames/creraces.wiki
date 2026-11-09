# Clones

`creraces:summon_clones` makes copies of the caster that repeat their movement around a centre point: turned, mirrored, offset or a little behind. A clone looks exactly like its owner (skin, armour, held items, addons), so nobody can tell which one is real. Clones can also repeat their owner's abilities and melee hits.

> [!NOTE]
> Clones follow the global [[Engine Formatting Standards|Home]].

---

## The Action

```json
{
    "type": "creraces:summon_clones",
    "center": { "from": "self", "forward": 3 },
    "duration": 400,
    "health": 10,
    "copy_abilities": true,
    "copy_attacks": true,
    "damage_multiplier": 0.5,
    "distract": true,
    "clones": [{ "rotation": 90 }, { "rotation": 180 }, { "rotation": 270 }]
}
```

- `clones`: (List) One entry per clone, at most 16:
  - `rotation`: ([[Scaling]]) Degrees your movement is turned around `center`. Default: `0`.
  - `mirror`: (String) `none`, `left_right` (you step left, it steps right) or `front_back`, measured from the way you faced when casting. Default: `none`.
  - `offset`: (Object) `right` / `up` / `forward` ([[Scaling]]) blocks, measured from the way you faced when casting. Default: `0`.
  - `delay`: ([[Scaling]]) Ticks the clone lags behind you, up to `100`. Default: `0`.
- `center`: ([[Positions]]) The point your movement is turned and mirrored around. Default: the caster. A clone with no rotation, mirror or offset stands right where you do, so move the centre away or give it an offset.
- `duration`: ([[Scaling]]) Ticks until the clones vanish; `-1` lasts until they break. Default: `200`.
- `health`: ([[Scaling]]) Damage a clone takes before it breaks. Only hits from someone count: walls, falls and water can't touch it. Default: `1`.
- `copy_abilities`: (Boolean) Clones cast every ability you cast, from where they stand and where they look. Default: `false`.
- `copy_attacks`: (Boolean) When you swing at something, each clone hits whatever is in its own reach, with your attack damage. Default: `false`.
- `damage_multiplier`: ([[Scaling]]) Scales copied hits and the `damage` actions of copied abilities. Default: `1`.
- `damage_to_owner`: ([[Scaling]]) The share of each hit a clone takes that you take as well: `1` passes on all of it, `0.5` half. The clone still takes the hit itself. Default: `0`.
- `distract`: (Boolean) Mobs hunting you near a clone go after the clone instead. Default: `false`.
- `replace`: (Boolean) Your earlier clones vanish first. Default: `true`.
- `on_break` / `on_expire`: (List) [[Actions]] run when a clone breaks (the attacker is the target) or runs out of time, with the clone as `self`.

A clone keeps your current Pehkui size, hitbox included, even as it changes. Clones vanish when you die, change dimension or get more than 96 blocks away, and they are never saved. Your own hits and abilities never hurt them, nor do your teammates' unless friendly fire is on.

## Copied Abilities

A clone repeats the ability's `creraces:actions` as if it were casting them. The `self` entity, the `self`, `look` and `forward` [[Positions]], and the aim of `raycast`, `beam` and `launch_projectile` all mean the clone. Stats, teams and ownership stay yours: the damage is yours, and summons and [[Data-Values]] name you. Clones pay no cost and have no cooldown.

Actions that only make sense on you are skipped, and the rest of the chain carries on: `bind`, `unbind`, `change_size`, `channel`, `claim_territory`, `clear_cooldowns`, `command`, `consume_item`, `dash`, `drop_item`, `durability`, `enchant`, `enter_pocket`, `expand_pocket`, `give_item`, `interact_block`, `item_animation`, `message`, `modify_value`, `morph`, `open_gui`, `place_block`, `recall_projectiles`, `set_customization`, `set_flag`, `sleep`, `smelt_item`, `steal_item`, `stop_sound`, `summon_clones`, `teleport`, `tether`, `toggle_state`, `unclaim_territory` and `update_block`. A held `beam` fires once. Clones move as you move, so your own `dash` already moves them.

`"creraces:copied_by_clones": false` on an ability keeps clones from repeating it, e.g. a transformation.

[[Conditions]] in copied actions read the clone as `self`: it shares your pose (sneaking), but holds no items and is never on the ground.

## Examples

- **Four corners:** `center` 3 blocks ahead, rotations `90`, `180` and `270`, as above.
- **Mirror image:** `{ "mirror": "left_right", "offset": { "right": 2 } }` walks beside you, stepping away when you step closer.
- **Echo:** `{ "delay": 20 }` follows your exact path a second later.

---
*See [[Actions]] for everything a copied ability can contain.*
