# Research

Research recipes define the hex-grid essence patterns players must assemble at the **Research Table** to unlock an [[Ability|Abilities]] scroll. They are loaded from `data/<namespace>/research_recipes/` at server-data reload.

> [!NOTE]
> Research recipes follow the global [[Engine Formatting Standards|Home]].

---

## File Location

```
data/<namespace>/research_recipes/<name>.json
```

`<name>` should match the ability's own file name exactly (e.g., `foxfire.json` for `creraces:foxfire`).

---

## Field Reference

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `ability` | ResourceLocation | ✔ | Fully-qualified ability ID granted on a successful craft (e.g., `creraces:foxfire`). |
| `level` | Integer | | Ability level written into the output scroll. Default: `1`. |
| `pattern` | Array | ✔ | List of `{q, r, essence}` cells in axial coordinates. |
| `positioned` | Boolean | | When `true`, cells must be placed at the **exact** q,r coordinates listed. When `false` (default), only the relative shape of the pattern is matched — it can be placed anywhere in the grid. |

### Pattern Cell

| Field | Type | Description |
| :--- | :--- | :--- |
| `q` | Integer | Axial column coordinate. |
| `r` | Integer | Axial row coordinate. |
| `essence` | String | Essence type ID: `fire`, `water`, `air`, `earth`, `light`, `dark`, `life`, `death`, `void`, `arcane`, `soul`. |

---

## Matching Behaviour

### `positioned: false` (default)

The engine normalises both the stored pattern and the player's current grid so that the minimum `(q, r)` corner sits at `(0, 0)`, then compares them. The pattern can therefore be placed **anywhere** in the hex grid as long as the relative shape and essence types are correct.

### `positioned: true`

The stored pattern coordinates are compared directly against the grid with no normalisation. Useful for large or spatially significant recipes that must occupy specific positions.

---

## Example

```json
{
  "ability": "creraces:foxfire",
  "level": 1,
  "pattern": [
    { "q":  0, "r":  0, "essence": "soul" },
    { "q":  1, "r":  0, "essence": "soul" },
    { "q": -1, "r":  0, "essence": "soul" },
    { "q":  0, "r":  1, "essence": "air"  },
    { "q":  0, "r": -1, "essence": "fire" }
  ]
}
```

`positioned` is omitted, so the cross pattern matches anywhere on the grid.

---

## Implementation Notes

- Loaded by `HexRecipeManager` (`SimplePreparableReloadListener`) registered in `CreRaces.init()`.
- The recipe list is cleared and rebuilt on every `/reload`.
- Non-positioned patterns are stored pre-normalised at load time; positioned patterns are stored as written.
- `ResearchTableBlockEntity.attemptCraft()` calls `HexRecipeManager.match()`, which requires an **Ink & Quill** in slot 0 and a **Blank Scroll** in slot 1. On success (outside creative) one essence per grid cell is drawn from storage next to the table, then from the Essence Belt, the quill loses one point of durability, and the scroll gains the ability NBT tag.
