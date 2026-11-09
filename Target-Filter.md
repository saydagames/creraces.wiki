# Target Filter

Target Filters decide which entities an area or event picks: `aoe`, `raycast`, `beam`, `has_entities`, the `target_filter` condition, and the `on_hit` / `on_kill` / `on_hurt` traits. Single-target actions pick their entity with `entity` instead (see [[Actions]]).

> [!NOTE]
> Target Filters follow the global [[Engine Formatting Standards|Home]].

---

## Technical Format
Filters are defined as a list of strings within a `targets` key.

```json
"targets": ["enemies", "!self"]
```

## Logic
Categories are evaluated in two steps:
1. **Deny Rules**: Any category prefixed with `!` is immediately blocked (takes precedence over all allow rules).
2. **Allow Rules**: If not denied, the entity must belong to at least one allowed category.

### Deny-Only Shorthand
If the `targets` array contains **only** negation entries and no positive allow categories, the engine automatically treats `"all"` as the allow baseline. This means `["!self"]` behaves identically to `["all", "!self"]` — you do not need to add `"all"` explicitly when your intent is "everyone except X".

### Typos
A rule that isn't recognized is reported at load time. If every allow rule failed to parse, the filter allows nobody, so a typo never widens what an action hits.

### Default Behavior
Without a `targets` key: `["enemies"]` for `aoe`, `raycast`, `beam`, `has_entities`, `on_hit` and `on_kill`; `["all"]` for `on_hurt`.

---

## Filter Categories

### Standard Selectors
- `all`: (Category) Matches every living entity in range.
- `self`: (Category) The player or entity that triggered the effect.
- `allies`: (Category) Entities on the same team as the caster. This includes the caster themselves and any tamed animals (pets) owned by the caster or their teammates.
- `enemies`: (Category) Entities that can be hurt by the caster (includes neutral mobs).
- `players`: (Category) Every player, allied or not, including the caster. Narrow it with `!self` or `!allies`.
- `mobs`: (Category) Every non-player living entity, allied or not (pets included). Narrow it with `!allies`.
- `owned`: (Category) Pets, servants and other mobs whose owner is the caster.

### What an Entity Is or Has
Rules only describe how an entity relates to the caster. Its type, race, effects or flags are checked with a `condition` next to the `targets` (on `aoe`, `raycast`, `beam`, `has_entities` and the event traits), with each candidate as the target:
- Zombies only: `"condition": { "type": "creraces:entity_type", "entity_type": "minecraft:zombie" }`
- Poisoned enemies: `"condition": { "type": "creraces:has_effect", "effect": "minecraft:poison" }`
- Spirits: `"condition": { "type": "creraces:flag", "flag": "spirit", "entity": "target" }`

### Operators
- `!`: (Prefix) Negates the following category. If a target matches a negated category, they are excluded even if they match an allowed one.

---

## Usage Examples
- **Damage Everyone Except Allies**: `["all", "!allies"]`
- **Friendly Healing (including self)**: `["allies"]`
- **Enemies Only (no self-damage)**: `["enemies"]`
- **Enemy Players Only**: `["players", "!allies"]`

---
> [!NOTE]
> Allied status is determined by the `RaceTeamManager`. Generally, vanilla teams and specific race-based alliances are respected.

---
*For where these filters are used, see [[Actions]] and [[Traits]].*

