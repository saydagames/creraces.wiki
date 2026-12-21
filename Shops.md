# Shops

Shops sell items and actions for coins and items. They are loaded from `data/<namespace>/shops/` at server-data reload. An **Item Shop** block opens one: in creative, an operator sneak-uses it with an empty hand to step through the loaded shops (or sets its block entity data `"shop"`). The block can't be broken in survival. An action opens one with `open_gui` and `"gui": "shop"` ([[Actions]]).

---

## File Location

```
data/<namespace>/shops/<name>.json
```

---

## Shop Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | Text | | The shop's title. Default: the `shop.<namespace>.<name>` translation. |
| `offers` | Array | ✔ | The offers, in the order the shop lists them. |
| `haggle` | Array | | Haggle rules for every offer. |

## Offer Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `result` | Item | ✔* | What the buyer gets. Goes back into the inventory, or drops when it's full. |
| `actions` | Array | ✔* | [[Actions]] run on the buyer. The interacted block is the Shop block, if there is one. |
| `icon` | Item | | What the shop shows. Default: `result`. Required when there is no `result`. |
| `name`, `description` | Text | | Default name: the icon's. |
| `price` | Object | | `coins` (Integer, from the coin balance) and `items` (Array of item costs). Default: free. |
| `condition` | [[Condition\|Conditions]] | | Players it fails for don't see the offer. |
| `stock` | Object | | `count` (Integer), `restock_days` (Number, in-game days after the first sale; `0` or absent: never), `shared` (Boolean, one stock for everyone; default `false`: each player has their own). |
| `haggle` | Array | | Haggle rules for this offer only. |
| `key` | String | | Name for the offer's sales record. Default: its position in `offers`. Set it so stock survives reordering. |

\* An offer has a `result`, `actions` or both.

**Item**: `item` (ID), `count` (default `1`), and `nbt` (SNBT) on 1.20.1 or `components` (Object) on 1.21.1.

**Item cost**: `item` (ID or `#tag`) and `count`, plus any key of the item filter in [[Conditions]] (`enchanted`, `min_durability`, ...).

**Haggle rule**: `percent` taken off the price (a negative percent adds to it) for players its `condition` passes (default: everyone). `reason` (Text) is shown under the price. Applying rules add up, to at most 100. Haggled prices round up.

---

## Example

```json
{
  "name": "shop.creraces.general_store",
  "haggle": [
    {
      "condition": { "type": "creraces:race", "races": ["creraces:goblin"] },
      "percent": 10,
      "reason": "shop.creraces.general_store.goblin"
    }
  ],
  "offers": [
    { "result": { "item": "creraces:bullets", "count": 16 }, "price": { "coins": 20 } },
    {
      "result": { "item": "minecraft:saddle" },
      "price": { "coins": 120, "items": [{ "item": "#minecraft:logs", "count": 8 }] },
      "stock": { "count": 1, "restock_days": 3, "shared": true }
    }
  ]
}
```
