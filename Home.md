# CreRaces Engine Wiki

Welcome to the CreRaces Engine Wiki. This documentation provides a comprehensive guide to defining races, abilities, traits and more within the CreRaces engine.

## 🧩 Categories & Identity Rules

To maintain a clean architecture and prevent logic conflicts, the engine uses a specific naming convention for JSON **Keys** and **Values**.

| Context | Purpose | Key Rule | Value Rule (Identity) |
| :--- | :--- | :--- | :--- |
| **Root Level** | **Engine Metadata** | `creraces:` prefix (e.g. `creraces:name`) | Namespaced (e.g. `creraces:dash`) |
| **Root Level** | **Categories** | **Unprefixed** (e.g. `utility`, `combat`) | N/A |
| **Nested Logic** | **Logic Properties** | **Unprefixed** (e.g. `type`, `chance`, `value`) | Namespaced (e.g. `creraces:dash`) |

---

## 📖 Documentation Index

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
- [[Customization]]: Player choices and persistent data.
- [[Abilities]]: Active ability slot system and keybinds.

---

### Guides (Soon)
- [[Creating-Your-First-Race]]
- [[Advanced-JSON-Inheritance]]
