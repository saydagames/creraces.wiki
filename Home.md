# CreRaces Engine Wiki

How to build races, abilities, recipes and the rest of CreRaces' content in JSON, from a datapack.

## Engine Formatting Standards

Engine fields (metadata, [[Passives]], built-in flags) use the `creraces:` prefix, and so do the types of [[Traits]], [[Actions]] and [[Conditions]] (e.g. `creraces:on_hit`).

Any unprefixed root-level key of a race is a **category**: a list of [[Traits]] under a name of your choice (e.g. `utility`).

### Common Keys
- Times are in ticks; a duration of `-1` is infinite. Values like operations and modes are lowercase.
- Colors are `"#RRGGBB"` or `"#AARRGGBB"`.
- `entity` (`self` / `target`) picks who an action or condition works on, and `position` (see [[Positions]]) where.
- `item`, `block` and `entity_type` take an ID or a `#tag`; `not_<key>` negates one.
- Any stored number (resources, states, cooldowns, attributes, ...) is a [[Scaling]] stat: check it with `compare`, change it with `modify_value`.

---

## Documentation Index

### Guides
- [[Creating-Your-First-Race]]
- [[Creating-Your-First-Ability]]

### Content
- [[Races]]: Race files, metadata and inheritance.
- [[Abilities]]: Ability files, types, slots and HUD bars.
- [[Passives]]: Root-level race flags.
- [[Traits]]: Event hooks and modifiers on a race.
- [[Globals]]: Event handlers and item powers not tied to a race.
- [Research & Recipes](Research): Research, altar, ritual and fairy source recipes.
- [[Spellcrafting]]: Spells players design, and the data that prices them.
- [[Shops]]: Item Shops and what they sell.
- [[Quests]]: Quest Board quests.
- [[Customization]]: Player choices in the Mirror.

### Logic & Scaling
- [[Actions]]: Every action.
- [[Conditions]]: Logic gates for actions and traits.
- [[Scaling]]: Numbers that read stats and resources.
- [[Data-Values]]: Typed persistent-data reads and writes.
- [[Target-Filter]]: Which entities an action picks.
- [[Positions]]: Where block actions, particles, summons and area searches happen.
- [[Templates]]: Reusable action lists with arguments.

### Reference
- [[Attributes]]: Custom attributes added by CreRaces.
- [[Damage-Types]]: Custom damage, tags and source tracking.
- [[World-States]]: The Spirit Moon and per-player states.
- [[Spirit-Realm]]: Flags and hooks for the spirit realm and possession.
- [[Configuration]]: Server and client settings.
- [[Origins-Bridge]]: How Origins addons become races, and what differs from Origins.
