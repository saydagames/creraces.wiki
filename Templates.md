# Templates

Templates are reusable action lists. Logic that several races or abilities share, such as claiming a territory node, lives in one file and each user calls it with its own arguments.

> [!NOTE]
> Templates follow the global [[Engine Formatting Standards|Home]].

---

## Defining a Template
A template is a file in `data/<namespace>/templates/`, holding an `actions` list. Its ID is its path: `data/creraces/templates/territory/claim_node.json` is `creraces:territory/claim_node`.

```json
{
    "actions": [
        { "type": "creraces:message", "text": "$(msg_claimed)", "actionbar": true },
        "$(on_claimed)"
    ]
}
```

Any string may hold `$(name)` placeholders:
- Inside a longer string, the argument is inserted as text.
- A string that is exactly `$(name)` takes the argument's JSON value whatever its type, so numbers, lists and objects can be passed.
- A list entry that is exactly `$(name)` with a list argument splices the list in, so callers can add their own actions in the middle of a template. An empty list adds nothing.

## Calling a Template

```json
{
    "type": "creraces:template",
    "template": "creraces:territory/claim_node",
    "args": {
        "msg_claimed": "msg.creraces.oread.claimed_success",
        "on_claimed": []
    }
}
```

The template runs like any action list, with the caller's target, position and event. A missing argument fails the action. Templates can call other templates.

## Built-in Templates

| ID | Arguments | Purpose |
| :--- | :--- | :--- |
| `creraces:territory/claim_node` | `anchor_y_offset`, `on_claimed`, `msg_already_has_node`, `msg_claimed`, `msg_relocated`, `msg_invalid_biome`, `msg_enemy_territory` | Placing a nymph node block: refuses a second node, claims territory, then runs `on_claimed`. |
| `creraces:shift_affinity` | `customization`, `state`, `value` | A tug-of-war affinity. With no affinity, or the same `value`, sets `customization` to `value` and adds 1 to `state`; any other value takes 1 off, and at 0 the customization is removed. |
| `creraces:territory/remove_node` | `on_removed`, `on_inspect` | Sneak-using the node block clears the node and runs `on_removed`; using it without sneaking runs `on_inspect`. |

---
*See [[Actions]] for everything a template can contain.*
