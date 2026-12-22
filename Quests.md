# Quests

Quest Boards offer each player two quests of every tier, tiers `1` to `5`, rolled fresh each in-game day. A quest taken becomes a scroll that tracks its own progress; a finished scroll is traded to a Guild Receptionist villager for dimes (5, 10, 20, 35 and 50 by tier).

Quests are JSON files in `data/<namespace>/quests/`; `data/mypack/quests/collect_string.json` is the quest `mypack:collect_string`.

---

## Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `tier` | Integer | `1` to `5`; the board never offers a tier outside that range. Default: `1`. |
| `name` | String | Lang key for the quest's name. |
| `description` | String | Lang key for the quest's description. |
| `duration_days` | Integer | In-game days to finish an accepted quest. An expired or abandoned quest stays off that player's board for as long. Default: `1`. |
| `objective` | Object | What to do, below. A quest without a valid objective is skipped with an error in the log. |

### Objective

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | String | `kill_entity`, `mine_block` or `collect_item`. |
| `target` | String | The entity, block or item ID, or a `#tag`. |
| `count` | Integer | How many. Default: `1`. |

`collect_item` counts the most of the item the player has held since accepting, so dropping and picking items up again earns nothing. The items counted are taken unless `KEEP_QUEST_ITEMS` is on ([[Configuration]]).

---

## Example

```json
{
  "tier": 1,
  "name": "quest.creraces.collect_string.name",
  "description": "quest.creraces.collect_string.description",
  "duration_days": 2,
  "objective": {
    "type": "collect_item",
    "target": "minecraft:string",
    "count": 16
  }
}
```
