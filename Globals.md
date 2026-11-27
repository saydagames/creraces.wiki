# Globals

Globals are event handlers not tied to a race or ability, one per file in `data/creraces/globals/`.

> [!NOTE]
> Globals follow the global [[Engine Formatting Standards|Home]].

---

## Reuse

A global file can use the same [[Traits]] blocks as a race: any unprefixed root key holding a list of traits applies to players on top of their race's traits.

> [!NOTE]
> `on_kill`, `on_hit`, `on_hurt`, `on_item_pickup`, `on_ability_use`, block interaction/place and damage modification reach every player. `on_tick`, `attribute_modifier`, `addon`, `aquatic_movement` and `food_multiplier` only reach players with a race; use the `on_world_tick` trigger for per-tick logic that must run for everyone.

For events with no player (a mob dying, a world tick), use the fields below.

## Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `trigger` / `triggers` | String / List | One or more of the triggers below. At least one required. |
| `enabled` | Boolean | Default: `true`. A datapack can disable a shipped handler by overriding the file with `"enabled": false`. |
| `whitelist` / `blacklist` | List | Entity ids or `#tag`s, matched against the event's **subject** entity (the dying/hurt/spawned entity). Empty whitelist = allow all; empty blacklist = block none. |
| `actor` | List | Ordered list of `killer`, `victim`, `victim_owner`, `nearest_player`. See below. |
| `actor_radius` | Double | Search radius for `nearest_player`. Default: `128`. |
| `condition` | [[Conditions]] | Optional. Evaluated against the resolved actor and the subject as `target`. |
| `actions` | List | [[Actions]] to run, actor as caster, subject as `target`. |

## Triggers

| Trigger | Subject | Notes |
| :--- | :--- | :--- |
| `on_entity_death` | The dying entity | Any `LivingEntity`, players included. |
| `on_player_death` | The dying player | A player death fires `on_entity_death` first, then this. |
| `on_entity_hurt` | The damaged entity | Any `LivingEntity`, for hits that land (as `on_hurt`). |
| `on_entity_spawn` | The spawned entity | |
| `on_world_tick` | Each online player | No natural subject — runs once per online player. |

## The Actor

Actions run as a player. A handler uses the first `actor` entry that resolves:

| Entry | Resolution |
| :--- | :--- |
| `killer` | The entity that caused the event, resolved through owned pets/servants/projectiles. |
| `victim` | The subject itself, if it's a Player. |
| `victim_owner` | The subject's owner (tamed pet or `creraces:servant_of`), resolved as a live, online Player. |
| `nearest_player` | The nearest player to the subject within `actor_radius`, including creative/spectator. |

Defaults: `on_entity_death`/`on_player_death`/`on_entity_hurt` → `[killer, victim, victim_owner]`; `on_entity_spawn` → `[nearest_player]`; `on_world_tick` → the ticking player itself.

An actor in another dimension doesn't count. With no actor, the handler is skipped.

## Target Binding

The subject is the action `target`. `creraces:remove_entity` fails on a player.

## Example

A tagged undead servant leaves Remains carrying its owner and type:

```json
{
    "trigger": "on_entity_death",
    "actor": ["victim_owner", "killer", "nearest_player"],
    "condition": {
        "type": "creraces:and",
        "conditions": [
            { "type": "creraces:entity_data", "key": "creraces:servant_of" },
            { "type": "creraces:entity_type", "mob_type": "undead" }
        ]
    },
    "actions": [
        {
            "type": "creraces:summon_entity",
            "entity": "creraces:remains_undead",
            "position": { "from": "target" },
            "tag_data": [
                { "key": "creraces:servant_of", "value": { "type": "uuid", "property": "owner", "entity": "target" } },
                { "key": "creraces:stored_entity", "value": { "type": "string", "property": "entity_type", "entity": "target" } }
            ]
        }
    ]
}
```

---
*See [[Data-Values]] for the `value` shape used by `tag_data`, and [[Traits]] for the trait blocks reusable here.*
