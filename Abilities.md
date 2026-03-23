# Abilities

Abilities are active or passive player-triggered skills that define a race's unique gameplay loop. They are defined via JSON files in `data/creraces/abilities/`.

> [!NOTE]
> Abilities follow the global [[Engine Formatting Standards|Home]].

---

---

## Ability Reference
For a step-by-step guide on creating custom skills, see the **[[Creating-Your-First-Ability]]** tutorial.

### Core Mechanics
- **`ACTIVE`**: Manual trigger with cost and cooldown.
- **`PASSIVE`**: Toggable permanent effects (persistent).
- **`INNATE`**: Unconditional racial traits.
- **`ULTIMATE`**: High-impact skills with global cooldowns.

### Cooldown & Haste
The `creraces:ability_haste` attribute reduces base cooldown speeds:
- **Calculation**: `Effective Cooldown = Base Cooldown * (1.0 - (Haste / 100))`
- **Standard Cap**: 40% reduction (unless configured otherwise).

### Integration
Abilities support [[Actions]], [[Conditions]], and [[Remote Documentation|Creating-Your-First-Ability#4-advanced-remote-documentation]] for extensive customization.

---

Explore the full catalog of [[Actions]] and [[Conditions]].
