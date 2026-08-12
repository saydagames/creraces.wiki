# Target Filter

Target Filters allow you to precisely define who is affected by [[Actions]] or [[Traits]]. They are used in AoE actions, auras, and entity conditions.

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

### Default Behavior
If the `targets` key is missing, the engine uses **Context-Aware Defaults** to balance safety and convenience:
- **Single-Target Buffs & Visuals**: `["enemies", "self"]` (e.g., `apply_effect` with radius 0, `modify_resource`, `spawn_particles`).
- **AOE & Damage Actions**: `["enemies"]` (e.g., `aoe`, `damage`, `beam`, `apply_effect` with radius > 0).

---

## Filter Categories

### Standard Selectors
- `all`: (Category) Matches every living entity in range.
- `self`: (Category) The player or entity that triggered the effect.
- `allies`: (Category) Entities on the same team as the caster. This includes the caster themselves and any tamed animals (pets) owned by the caster or their teammates.
- `enemies`: (Category) Entities that can be hurt by the caster (includes neutral mobs).
- `players`: (Category) Filters for player entities only.
- `mobs`: (Category) Filters for non-player living entities.

### Parameterized Selectors
These accept a value after the colon and can be negated with `!` like standard selectors.
- `is_spirit`: Matches players currently in the spirit realm.
- `has_effect:<id>`: Matches entities that have the specified mob effect active (e.g., `has_effect:minecraft:poison`). Namespace defaults to `minecraft:` if omitted.
- `race:<id>`: Matches players whose active race matches the given ID (e.g., `race:creraces:elf`). Namespace defaults to `creraces:` path match if no colon is provided.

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

