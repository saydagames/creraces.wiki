# Globals

Globals are event handlers that are not attached to a race or an ability. They live in `data/creraces/globals/`, one handler per file, and fire on world/entity events — a servant dying regardless of who killed it, an entity taking damage, an entity spawning, or every server tick.

> [!NOTE]
> Globals follow the global [[Engine Formatting Standards|Home]].

---

## File Location

`data/creraces/globals/*.json` — one JSON object per file, discovered the same way as [[Races]] and [[Abilities]]. Server-side only; nothing here needs client sync.

## Reuse

A global file can use the exact same [[Traits]] blocks a race JSON uses — any unprefixed, non-reserved root key holding an array of trait objects (`on_tick`, `on_kill`, `attribute_modifier`, `addon`, ...) is applied to players in addition to their own race's traits. [[Actions]] and [[Conditions]] are shared across all three tiers already, so anything usable in a race or ability works here too.

> [!NOTE]
> **Scope.** Hooks dispatched from shared event handlers — `on_kill`, `on_hit`, `on_hurt`, `on_item_pickup`, `on_ability_use`, block interaction/place, and damage modification — reach every player. Hooks that live inside race-scoped systems — `on_tick` (the resource ticker), `attribute_modifier`, `addon`, `aquatic_movement`, `food_multiplier` — only reach players who have selected a race, because those systems exit early otherwise. With `FORCED_SELECTION` enabled (the default) that only excludes the pre-selection state. For per-tick logic that must run for everyone, use the `on_world_tick` trigger instead.

For events that have no player subject at all (a mob dying, a world tick), use the `trigger`/`condition`/`actions` fields below instead — a trait's hooks all take a `Player`, so there's nothing to reuse for a subject-less event.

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
| `on_entity_hurt` | The damaged entity | Any `LivingEntity`. |
| `on_entity_spawn` | The spawned entity | |
| `on_world_tick` | Each online player | No natural subject — runs once per online player. |

## The Actor

Every action needs a real `Player` as its caster, so a handler resolves one before running, trying each `actor` entry in order until one succeeds:

| Entry | Resolution |
| :--- | :--- |
| `killer` | The entity that caused the event, resolved through owned pets/servants/projectiles. |
| `victim` | The subject itself, if it's a Player. |
| `victim_owner` | The subject's owner (tamed pet or `creraces:servant_of`), resolved as a live, online Player. |
| `nearest_player` | The nearest player to the subject within `actor_radius`, including creative/spectator. |

Defaults: `on_entity_death`/`on_player_death`/`on_entity_hurt` → `[killer, victim, victim_owner]`; `on_entity_spawn` → `[nearest_player]`; `on_world_tick` → the ticking player itself.

The resolved actor must be in the subject's own level — every action derives its world from the caster, so a cross-dimension actor is never used. If no actor resolves, the handler is skipped and logged at DEBUG; this is a normal outcome (nobody was around), not an error.

## Target Binding

The event's subject is bound as the action `target`, so actions and conditions that default to the target (and `"entity": "target"`, `"from": "target"` positions, `creraces:remove_entity`) work exactly as they do inside an `aoe`. Note: `creraces:remove_entity` returns `false` (breaking the action chain) when its target is a Player.

## Error Handling

Nothing thrown from a handler's condition or actions propagates into the game — a failure is caught, logged once per handler/action/reason (so a per-tick handler can't spam the log), and the next handler still runs.

## Example

The mod's own undead-remains handler — a tagged undead servant, on death, leaves Remains carrying its owner and original type:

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
