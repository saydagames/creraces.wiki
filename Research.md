# Research

Research recipes define the hex-grid essence patterns players must assemble at the **Research Table** to unlock an [[Ability|Abilities]] scroll, or to write a [[spell glyph|Spellcrafting]]. They are loaded from `data/<namespace>/research_recipes/` at server-data reload.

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
| `ability` | ResourceLocation | ✔* | Fully-qualified ability ID granted on a successful craft (e.g., `creraces:foxfire`). |
| `area`, `function` | ResourceLocation | ✔* | A spell area or function to write onto an **Empty Spell Glyph** instead (e.g., `"area": "creraces:sphere"`). |
| `level` | Integer | | Ability level written into the output scroll. Default: `1`. |
| `pattern` | Array | ✔ | List of `{q, r, essence}` cells in axial coordinates. |
| `positioned` | Boolean | | When `true`, cells must be placed at the **exact** q,r coordinates listed. When `false` (default), only the relative shape of the pattern is matched — it can be placed anywhere in the grid. |

\* A recipe has exactly one of `ability`, `area` or `function`. A recipe only matches when slot 1 holds the blank it writes on.

### Pattern Cell

| Field | Type | Description |
| :--- | :--- | :--- |
| `q` | Integer | Axial column coordinate. |
| `r` | Integer | Axial row coordinate. |
| `essence` | String | Essence type ID: `fire`, `water`, `air`, `earth`, `light`, `dark`, `life`, `death`, `void`, `arcane`, `soul`, `time`. |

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

---

## Crafting

Needs an **Ink & Quill** in slot 0 (feather, glass bottle and ink sac) and, in slot 1, a **Blank Scroll** (three paper and a string) for abilities or an **Empty Spell Glyph** (paper and lapis) for spell glyphs. Outside creative, each grid cell takes one essence from storage next to the table, then from the Essence Belt, and the quill loses one durability.
