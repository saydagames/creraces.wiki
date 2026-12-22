# Research & Recipes

CreRaces' own recipe types: research recipes, and the Runic Altar, Runic Ritual and Fairy Source recipes. All of them show in JEI.

## Research Recipes

A research recipe is a hex-grid essence pattern that, laid out at the **Research Table**, writes an [ability](Abilities) scroll or a [spell glyph](Spellcrafting). They are loaded from `data/<namespace>/research_recipes/` on each data reload.

---

### File Location

```
data/<namespace>/research_recipes/<name>.json
```

`<name>` should match the ability's own file name exactly (e.g., `foxfire.json` for `creraces:foxfire`).

---

### Field Reference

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

### Example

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

Each grid cell uses one essence. The table lists only the inventory items in `#creraces:research_table_items`; add an item to the tag to show it there.

---

## Runic Altar Recipes

The **Runic Altar** crafts from eight slots in a ring around the result, while a fuelled Runic Pillar stands on each of its four diagonals; each craft uses one fuel per pillar. Pillars only take items in `#creraces:runic_fuel` (lapis by default). These are datapack recipes in `data/<namespace>/recipes/` (`recipe/` on 1.21.1).

**Shaped** (`creraces:runic_altar_shaped`): `pattern` is the altar as it looks, three rows of three, with a space for an empty slot. The middle must be a space. `key` maps each symbol to an ingredient (item or tag).

```json
{
  "type": "creraces:runic_altar_shaped",
  "pattern": ["MCM", "L L", "MBM"],
  "key": {
    "M": { "item": "minecraft:mossy_cobblestone" },
    "C": { "item": "minecraft:cobblestone" },
    "L": { "item": "minecraft:lapis_lazuli" },
    "B": { "item": "minecraft:lava_bucket" }
  },
  "result": { "id": "creraces:rune_clear", "count": 1 }
}
```

**Shapeless** (`creraces:runic_altar_shapeless`): `ingredients` is a list of 1 to 8 ingredients, in any slots, with every other slot empty.

Both types take an optional `fuel` ingredient, which all four pillars must hold, such as `"fuel": { "item": "minecraft:lapis_lazuli" }`. Without it any runic fuel works. A fuel outside `#creraces:runic_fuel` can never go in a pillar, so add it to the tag too.

On 1.20.1 the result uses `"item"` instead of `"id"`. Buckets and other crafting remainders are left in their slot.

---

## Runic Ritual Recipes

A **ritual circle** (a Runic Stepping Stone ringed by eight Runic Enhancers, run from a Runic Control Panel) reads the eight items on its enhancers as a ritual recipe, which names the race the player on the stone becomes. The relic and the enhancers' items are used up. A race with no ritual recipe can't be reached this way, and recipes whose race isn't loaded are skipped. JEI's Runic Structures tab shows how the altar and the circle are built.

**Shaped** (`creraces:runic_ritual_shaped`): `pattern` and `key` work as for the altar, read as the circle looks from the panel: the bottom row is the side nearest the panel. **Shapeless** (`creraces:runic_ritual_shapeless`): `ingredients`, 1 to 8.

| Field | Type | Description |
|-------|------|-------------|
| `race` | ID | The race the ritual turns the player into. Required. |
| `relic` | ingredient | What the panel's relic slot must hold. Optional; any item in `#creraces:runic_relics` by default. The relic slot only takes that tag, so add a new relic to it too. |

```json
{
  "type": "creraces:runic_ritual_shaped",
  "pattern": ["SPS", "P P", "SPS"],
  "key": {
    "P": { "item": "creraces:earth_essence_shard" },
    "S": { "item": "creraces:life_essence_shard" }
  },
  "race": "creraces:dryad"
}
```

If two recipes fit the same items, the one whose id sorts first wins and a warning is logged.

---

## Fairy Source Recipes

An item thrown into Fairy Source turns into `result`, times the size of the thrown stack. Datapack recipes in `data/<namespace>/recipes/` (`recipe/` on 1.21.1); `ingredient` takes an item or a tag.

```json
{
  "type": "creraces:fairy_source",
  "ingredient": { "item": "minecraft:sugar" },
  "result": { "id": "creraces:fairy_dust", "count": 1 }
}
```

On 1.20.1 the result uses `"item"` instead of `"id"`.
