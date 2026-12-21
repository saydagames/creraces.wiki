# CreRaces Engine Wiki

How to define races, abilities and traits in JSON.

## Engine Formatting Standards

Engine fields (metadata, [[Passives]], built-in flags) use the `creraces:` prefix. [[Traits]] used inside them must be namespaced (e.g. `creraces:dash`).

Any unprefixed root-level key is a **category**: a list of [[Traits]] under a name of your choice (e.g. `utility`).

### Common Keys
- Times are in ticks; a duration of `-1` is infinite. Values like operations and modes are lowercase.
- Colors are `"#RRGGBB"` or `"#AARRGGBB"`.
- `entity` (`self` / `target`) picks who an action or condition works on, and `position` (see [[Positions]]) where.
- `item`, `block` and `entity_type` take an ID or a `#tag`; `not_<key>` negates one.
- Any stored number (resources, states, cooldowns, attributes, ...) is a [[Scaling]] stat: check it with `compare`, change it with `modify_value`.

---

## Documentation Index

### Core
- [[Races]]: How to define race JSON files and metadata.
- [[Passives]]: Root-level race flags.
- [[Traits]]: Event hooks and modifiers on a race.
- [[Globals]]: Event handlers not tied to a race or ability.

### Logic & Scaling
- [[Actions]]: Every action.
- [[Conditions]]: Logic gates for actions and traits.
- [[Scaling]]: Numbers that read stats and resources.
- [[Data-Values]]: Typed persistent-data reads and writes.
- [[Target-Filter]]: Which entities an action picks.
- [[Positions]]: Where block actions, particles, summons and area searches happen.
- [[Templates]]: Reusable action lists with arguments.

### Systems
- [[Attributes]]: Custom attributes added by CreRaces.
- [[Configuration]]: Global server and platform-specific settings.
- [[Customization]]: Player choices and persistent data.
- [[Damage-Types]]: How to add custom damage, tags, and source tracking.
- [[Abilities]]: Ability files, types and slots.
- [[Spellcrafting]]: Spells players design, and the data that prices them.
- [[Shops]]: Item Shops and what they sell.

### Spirit Realm
- [[Spirit-Realm]]: Entering it and what it changes.
- [[World-States]]: The Spirit Moon and per-player states.

### Origins Bridge
- [[Races#3-origins-addons]]: How Origins addons become races.
- [[Origins-Bridge]]: Bridge reference, including what it does differently from Origins.

---

### Guides
- [[Creating-Your-First-Race]]
- [[Creating-Your-First-Ability]]
