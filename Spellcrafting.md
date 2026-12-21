# Spellcrafting

Players of mana races design their own spells at the **Spellcrafting Table** and write them onto spell pages; reading a page teaches the spell. Each area and function a spell uses is a **spell glyph**, written at the [[Research Table|Research]] and used up when the spell is written. Every part of a spell adds to or takes from one total, and a spell can only be written, learned or cast when that total, plus the caster's `creraces:spell_balance` [[attribute|Attributes]], is `0` or below. Everything that prices or shapes a spell is data, loaded from `data/<namespace>/spellcrafting/`.

> [!NOTE]
> Spellcrafting files follow the global [[Engine Formatting Standards|Home]].

---

## Folders

Every `.json` in each folder is read, whatever its name, from every namespace.

| Folder | Holds | Combining |
| :--- | :--- | :--- |
| `modifiers/` | Every cost and default. | Merged entry by entry; a higher-priority pack replaces whole entries. |
| `blacklist/` | IDs and `#tags` no spell may use. | All files add to one list. |
| `areas/` | Area definitions. | One per file; the file's path is its ID. |
| `functions/` | Function definitions. | One per file. |
| `spells/` | Premade spells, for loot tables. | One per file. |

---

## Modifiers

```json
{
    "steps": {
        "duration": { "default": 10, "step": 5, "min": 5, "max": 600 },
        "time": { "default": 3, "step": 0.5, "min": 0, "max": 30, "cost": -1.5 },
        "mana": { "default": 50, "step": 10, "min": 0, "max": 1000, "cost": -2 },
        "origin": { "step": 1, "max": 16, "cost": 0.5 }
    },
    "stacking": { "areas": 1.5, "functions": 1.5 },
    "areas": { "creraces:sphere": { "cost": 3, "size_step": 1.5 } },
    "functions": { "creraces:effect": { "cost": 1 } },
    "effects": {
        "default": { "cost": 30, "strength_step": 10, "duration_step": 5 },
        "minecraft:blindness": { "cost": 5, "strength_step": 2, "duration_step": 1 }
    },
    "sacrifices": { "health": { "cost": -1 }, "items": { "minecraft:diamond": { "cost": -6 } }, "tamed": { "default": { "cost": -8 } } },
    "conduits": { "empty": { "cost": 3 }, "default": { "cost": -1 } },
    "triggers": { "vocal": { "cost": -2, "per_word": -0.5, "min": -5 } }
}
```

| Section | Description |
| :--- | :--- |
| `steps` | Spell-wide settings: their default, step size and range. `cost` is what one step above the default adds; a step below takes it off. Duration has no cost here, since each timed function prices it. |
| `stacking` | The second and later area or function cost this many times more each; discounts aren't stacked. |
| `areas`, `functions` | `cost`, plus `size_step` or `strength_step` per step of the area's size or the function's strength. A function's `toggles` object prices each of its toggles, e.g. `{ "silk_touch": 2 }`. |
| `effects`, `entities`, `blocks`, `particles`, `sounds` | Entries keyed by ID or `#tag`: `cost`, `strength_step`, `duration_step`. A function's entry overrides the function's own step costs. |
| `sacrifices` | `health` and `hunger` per point, `experience` per level; `items` and `tamed` keyed by ID or `#tag`. |
| `conduits` | Item IDs or `#tags`, plus `empty` for the bare hand. Rituals have no conduit. |
| `triggers` | `gesture`: `cost`, `per_effort` (path length over its size). `vocal`: `cost`, `per_word`. `ritual`: `cost`, `per_candle`, `per_effort`. `min` caps the discount. |

Any ID a section doesn't list uses its `default`, so other mods' effects and creatures work out of the box at a high cost.

---

## Blacklist

```json
{ "effects": ["minecraft:bad_omen"], "entities": ["minecraft:wither"], "blocks": ["#minecraft:wither_immune"] }
```

Sections: `effects`, `blocks` (`break_blocks` leaves these alone), `entities`, `particles`, `sounds`, `items` (conduits and sacrifices), `areas`, `functions`.

---

## Areas

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | String | Lang key. |
| `preview` | String | How the composer draws it: `self`, `sphere`, `cube`, `circle`, `square`, `ring`, `shell`, `dome`, `cone`, `line`, `beam`, `disc`, `wall`, `pillar`, `dot`, `projectile`, `linger` (a fixed circle; its `size` is the seconds it lasts). |
| `size` | Object | `default`, `step`, `min`, `max` of its radius or length. Leave it out for a fixed area. |
| `origin_height` | Number | How far above the feet the area starts. Default: `0`. |
| `aim_height` | Number | How far above the aimed spot an aimed area starts. Default: `origin_height`. |
| `needs_caster` | Boolean | The area acts on the caster alone, as `self` does, so a Spell Stone won't hold a spell with it. Default: `false`. |
| `placement` | List | How a spell may say where the area starts: `relative` (a spot around the caster) and `aimed` (where the caster looks). Empty keeps it on the caster, as `self` and `projectile` do. Default: `["relative"]`. |
| `actions` | List | [[Actions]] that find the targets. `"$(entity_functions)"` is where the functions run on each entity; `"$(block_functions)"` takes the block and area functions. |
| `geometry` | Object | Shape keys (as in `aoe`) handed to the block and area functions. |
| `particles` | Object | One action per design particle, with `"$(particle)"` filled in. |

Every template can use `"$(size)"` and `"$(origin)"` (a [[Positions|position]] at the area's start).

---

## Functions

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | String | Lang key. |
| `registry` | String | Makes the spell pick an entry from `effects`, `entities`, `blocks`, `particles`, `sounds` or `items`, priced by that modifiers section. |
| `strength` | Object | `default`, `step`, `min`, `max` of its one setting. |
| `timed` | Boolean | Lasts for the spell's duration, priced per duration step. Default: `false`. |
| `can_last_forever` | Boolean | Lets a `timed` function last forever. `"$(duration_ticks)"` is then `-1`, which `place_block` and `summon_entity` lifetimes and `apply_effect` durations all read as forever. Default: `false`. |
| `toggles` | Object | On/off settings, each a button on the function's row: `{ "fortune": { "name": <lang key>, "label": "F", "on": 3, "off": 0, "excludes": ["silk_touch"] } }`. The template reads `"$(fortune)"` as `on` or `off` (default `true` / `false`); turning one on turns off those it `excludes`. |
| `coordinates` | Boolean | The spell names a destination block, typed in under the function rows (or **Here** for the block you stand on). The template reads its centre as `"$(x)"`, `"$(y)"`, `"$(z)"`. Default: `false`. |
| `target` | String | `entities` runs on everything the area hits; `area` runs once with the area's `geometry` added. Default: `entities`. |
| `actions` | List | [[Actions]], with `"$(entry)"`, `"$(strength)"`, `"$(duration)"` (seconds), `"$(duration_ticks)"`, `"$(blacklisted_blocks)"` and each toggle. |

---

## Spells

```json
{
    "name": "Spark",
    "areas": [{ "area": "creraces:sphere", "size": 3, "origin": { "aim": 12 } }],
    "functions": [{ "function": "creraces:damage", "strength": 4 }],
    "duration": 10, "time": 3, "mana": 50,
    "sacrifices": [{ "type": "health", "amount": 2 }, { "type": "item", "id": "minecraft:diamond", "amount": 1 }],
    "design": { "particles": ["minecraft:flame"], "sounds": ["minecraft:entity.blaze.shoot"] },
    "conduit": "minecraft:stick",
    "trigger": { "type": "vocal", "phrase": "ignis flare" }
}
```

Numbers left out take their defaults; a `duration` of `-1` lasts forever (see [[Spellcrafting#levels-and-pools]]). A function's `toggles` lists the ids of its toggles that are on, e.g. `"toggles": ["silk_touch"]`, and `destination` is `[x, y, z]` for one with `coordinates`. An area's `origin` is either `{ "forward", "up", "right" }` in blocks around the caster or `{ "aim": 12 }`, wherever the caster looks when the spell goes off (rituals included), at most that far away; left out, the area starts on the caster. Either distance takes points from the `origin` pool, and the area's `placement` has to allow it. In the composer each area row switches between **Relative** (drag the dot in the previews) and **Aimed** (drag it to set the distance). `conduit` is an item ID or `empty`. Sacrifice types: `health` and `hunger` (points), `experience` (levels), `item` (`id`, `amount`) and `tamed` (`id`; one of the caster's own, nearby); each can be listed once. `design` holds up to `SPELL_MAX_PARTICLES` particles and `SPELL_MAX_SOUNDS` sounds (see [[Configuration]]). Triggers:
- `gesture`: `points`, the stroke as `[x, y]` pairs. Drawn by holding right-click at the sky with the conduit in hand and looking along the shape: the crosshair is the pen, and the stroke shows in the air as white particles everyone nearby can see. The spellbook's **View gesture** button shows the stroke.
- `vocal`: `phrase`, said in chat while holding the conduit.
- `ritual`: `strokes`, a list of strokes of `[x, y]` pairs, and `candles` as `[x, y]` points. The table's paint tool builds them from shapes (corners, curved or straight), lines between corners (which is how stars are drawn), freehand strokes and candles on the lines. Its select tool moves any of these or deletes it (Delete key or button); dragging a picked shape's corner resizes and turns it, and candles on a shape move with it.
  - In the world, chalk draws on the floor while right-click is held; left-click or sneak + right-click rubs lines out. Left-clicking a candle with anything in hand takes it off and drops it; chalk takes a candle before the line under it. A candle used on a line stands on it, and flint and steel or a fire charge lights it. Lighting the last candle of a matching drawing casts it from its middle. Like gestures, size doesn't count, and neither do stroke order, direction, turning or mirroring; each candle has to stand near its point.
  - A ritual's **Chalk guide** button in the spellbook shows its shape on the floor to its caster only. It follows the crosshair while chalk is in hand; sneak and scroll to resize it, and right-click to pin it. It goes when the drawing is finished, the caster walks 48 blocks away, or the button is pressed again.
  - A drawing that matches one of its drawer's rituals is tidied into the spell's clean shape, and its candles move onto the spell's candle spots, still burning if they were lit. Candles only go out when the spell is cast.
  - Chalk comes in every dye colour (chalk + dye), and its lines keep that colour, tidied or not. An **eraser** rubs out only the bit of line under the crosshair; hold left-click to sweep it across a drawing.
  - A line rubs out when the block under any part of it goes, unless the `unstable_chalk` config option is off.

While a spell channels, the action bar shows its name and the time left.

A page stores the whole spell under `Spell`, or a premade spell's ID under `SpellId`, e.g. a loot function setting `{SpellId:"creraces:spark"}`. The `creraces:chests/spell_pages` loot table is added to a few vanilla chests.

---

## The Table

The table holds an **Ink and Quill**, an **Empty Spell Page** and four slots each for area and function glyphs. Only the top slot of each is open at first; another opens every `SPELL_PRESTIGE_INTERVAL` levels, up to `SPELL_MAX_COMPONENTS`. Each slot's settings sit beside it. Writing turns the empty page into the spell and uses up the glyphs and one use of the ink.

Glyphs come from research recipes with an `area` or `function` result (see [[Research]]). An empty spell glyph is paper and lapis; an empty spell page is paper and an amethyst shard.

A written glyph shows `item/glyph_area` or `item/glyph_function`. To give one area or function its own texture, add an override to `models/item/spell_glyph.json` with the predicate `"<namespace>:<area|function>/<path>": 1`, as `"creraces:function/effect"` does.

---

## Spell Stone

A block that holds a written spell page and an **Arcane Essence Bottle**, and casts the spell when stepped on, clicked, broken or powered, whichever triggers are switched on. It faces whoever placed it, like a dispenser. A setting limits who may set it off: anyone, the owner's race team or the owner alone. Redstone always may.

Whoever puts the page in owns the stone and must be able to cast the spell themselves. Ritual spells, spells with sacrifices and `needs_caster` areas are refused. The owner, their race team and operators may change the stone. It casts through a stand-in player with the owner's name and race team, its eyes just outside the stone's face, so areas start there (`"from": "eyes"`) and point out of the face. The spell spares the owner's team as their own casts would.

Each cast drains one bottle use per 50 mana, rounded to the nearest use and at least one, then the stone waits a second. Hoppers put Arcane Essence Bottles in and take spent glass bottles out, but never reach the page.

---

## Cloning

At a smithing table, a **Cloning Template**, a written ability scroll, spell page or spell glyph, and an empty one of the same kind make a copy. The template and the empty one are used up; the original stays. Seven amethyst shards, a template and a block of stone bricks craft two templates. Templates turn up now and then with the spell pages in vanilla chests.

---

## Levels and Pools

Casting earns spellcasting XP; every level gives one point to put into a pool for good. Pools are `area`, `strength`, `duration`, `time`, `mana` and `origin`. A spell may move each of these away from its default by as many steps as the caster has points in the pool, counted over all of its entries. A duration of forever takes a full `duration` pool (`SPELL_POOL_MAX_DURATION` points), costs that many steps, and only works when every timed function has `can_last_forever`. Every `SPELL_PRESTIGE_INTERVAL` levels a spell may hold one more area and one more function. See [[Configuration]].

The **Spellbook** item lists known spells, forgets them and spends points; the *Open Spellbook* key (unbound by default) opens it while one is carried. `/creraces spell` lists your spells and spends points; operators can also `learn`, `learnjson`, `cast` and set a `level`.

---

## GUI Parts

The spell screens are built from stretchable parts in `assets/creraces/textures/gui/parts/`: `panel`, `inset`, `slot`, `slot_locked`, `button`, `button_hover`, `button_disabled`, `tab`, `tab_selected`, `tab_selected_first`, `field`, `field_focused`, `scrollbar`, `scroll_thumb`, `bar`, `bar_fill`, `divider` and `divider_vertical`. Each is drawn as a nine-slice: corners keep their size, edges and middle tile to fit. `parts.json` beside them sets each part's `border` and `"fill": "stretch"` to stretch instead of tile; resource packs can override single entries, retexture parts or add new ones. Tab icons are plain textures in `textures/gui/icons/`.

*See [[Actions]] for the shape keys and [[Attributes]] for `spell_balance`.*
