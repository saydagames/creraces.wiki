# CreRaces Engine Wiki

Welcome to the CreRaces Engine Wiki. This documentation provides a comprehensive guide to defining races, abilities, traits and more within the CreRaces engine.

## Engine Formatting Standards

The CreRaces engine uses the `creraces:` prefix to identify **Engine Components**, such as metadata, [[Passives]], and built-in flags. This ensures a clean separation between core engine logic and user-defined data. Any [[Traits]] used within any **Engine Components** MUST be namespaced (e.g. `creraces:dash`).

Any root-level key that is **unprefixed** is automatically treated as a **Category**. This allows the engine to discover and load modular traits from custom collections (e.g., `utility` or `combat_traits`) to better keep track of logic.

---

## Documentation Index

### Core Architecture
- [[Races]]: How to define race JSON files and metadata.
- [[Passives]]: Root-level behavioral flags and hardcoded properties.
- [[Traits]]: Modular components for complex behaviors.

### Logic & Scaling
- [[Actions]]: Catalog of available "verbs" (verbs) for effects.
- [[Conditions]]: Logic gates for actions and traits.
- [[Scaling]]: Dynamic math and attribute-based scaling.
- [[Target-Filter]]: Complex targeting logic (enemies vs allies).

### Systems
- [[Attributes]]: Custom attributes added by CreRaces.
- [[Configuration]]: Global server and platform-specific settings.
- [[Customization]]: Player choices and persistent data.
- [[Damage-Types]]: How to add custom damage, tags, and source tracking.
- [[Abilities]]: Active ability slot system and keybinds.
- [[Territory]]: Chunk-based territory claiming, faction groups, and inter-race diplomacy. (Coming Soon)

### Dimensional Architecture
- [[Spirit-Realm]]: State-driven dimensional overlays and Temporal Synchronization.
- [[World-States]]: Global celestial events (Spirit Moon, Lunar Cycles).

---

### Guides
- [[Creating-Your-First-Race]]
- [[Creating-Your-First-Ability]]
- [[Advanced-JSON-Inheritance]] (Coming Soon)
