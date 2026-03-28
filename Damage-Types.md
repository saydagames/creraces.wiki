# Damage Types

While Minecraft handles the registry and JSON structure for damage types, the CreRaces engine provides specific hooks for **dynamic scaling** and **specialized resistance logic** via custom damage tags and source-attribution.

---

## Engine-Specific Tags

The engine uses standard Minecraft damage tags to categorize sources for specialized trait logic. To integrate a new damage type into the `resistance systems`, add it to these tags in `data/creraces/tags/damage_type/`:

| Tag | Purpose |
| :--- | :--- |
| `#creraces:is_magic` | Used for damage that interacts with **Magic Resistance** or **Shielding** traits. |
| `#creraces:is_physical` | Used for damage that interacts with **Physical Protection** or **Armor-Based** traits. |
| `#creraces:is_true` | Used for damage that should **bypass** most engine-evaluated standard defenses. |

---

## Persistent Source Attribution

The engine extends combat by allowing effects (like `Ratvenom`) to "remember" who applied them even after a projectile or initial attack is gone. This enables **Ability Power (AP)** or **Attack Damage (AD)** scaling to be applied dynamically on every tick of an effect.

### NBT Attribution
When applying custom effects in Java, ensure you store the attacker's UUID in the victim's data under `creraces:source`.
- **Scaling**: This allows the ticking logic to dynamically calculate damage based on the *attacker's* current stats.
- **Death Messages**: Ensures that when a player dies to a periodic effect, they see the `<id>.player` variant of the death message for proper credit.

---

## Usage in Actions

Custom damage types are referenced by their registry ID in the `creraces:damage` action:

```json
{
  "type": "creraces:damage",
  "amount": { "base": 5.0, "scales_with": "creraces:ap" },
  "damage_type": "creraces:boiling"
}

---
*For damage-related logic, see [[Actions]].*
```
