# Data Values

A Data Value is one typed piece of entity data: a literal, or read from an entity. Unlike [[Scaling]], it can be a string, boolean or UUID.

> [!NOTE]
> Data Values follow the global [[Engine Formatting Standards|Home]] standards.

---

## JSON Formats

### 1. Literal (Shorthand)
A plain JSON value. Its type is inferred: numbers become `double`, booleans stay `boolean`, everything else is a `string`.
```json
"value": 5
"value": "minecraft:zombie"
"value": true
```

### 2. Typed Object
The full form, used whenever the value must be read from an entity rather than supplied directly.
```json
"value": {
  "type": "uuid",
  "entity": "target",
  "property": "owner"
}
```

---

## Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | String | `string`, `int`, `double`, `boolean`, or `uuid`. Defaults to the field's own type where it has one (`double` for the `value` of `modify_entity_data` and `entity_data`), otherwise `string`. |
| `entity` | String | `self` (the caster) or `target`. Which entity to read from. Default: `self`. |
| `value` | Any | A literal of the declared type. |
| `key` | String | Reads this persistent-data key off `entity`. |
| `property` | String | Reads an intrinsic property of `entity` instead of a data key. See below. |
| `scaling` | Object | A [[Scaling]] object, evaluated as the value. `int`/`double` types only. |

Exactly one of `value` / `key` / `property` / `scaling` is used per Data Value. If none is given, `type: uuid` defaults to `property: uuid` and `type: string` defaults to `property: entity_type`.

> [!NOTE]
> `entity` inside a Data Value selects which entity to **read the value from**; the action's own `entity` selects which entity it **acts on**. A `tag_data` entry's `value` commonly reads from `target` while the action itself writes onto a third, freshly-created entity.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `uuid` | uuid | The entity's own UUID. |
| `owner` | uuid | The entity's owner, or its `creraces:servant_of` tag. Works while the owner is offline. |
| `entity_type` | string | The entity's registry id (e.g. `minecraft:zombie`). |
| `name` | string | The entity's display name. |

---

## Type Coercion

A stored `key` or a `property` is converted to the declared `type`; `property: owner` with `type: string` gives the UUID as text.

## Persistent Data Keys In Use

| Key | Type | Meaning |
| :--- | :--- | :--- |
| `creraces:servant_of` | uuid | Owned by this player — used for both living servants and their Remains. |
| `creraces:stored_entity` | string | The entity type Remains restore to when raised. |
| `creraces:source` | uuid | Who applied a damage-over-time effect (rat venom, boiling, bleeding). |
| `creraces:charm_source` | uuid | Who applied Charmed. |

---
*For write access to these keys, see [[Actions]]'s `modify_entity_data`, `summon_entity`'s `tag_data` and `place_block`'s `data`. For read access as a condition, see [[Conditions]]'s `entity_data` and `block_data`.*
