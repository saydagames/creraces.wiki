# Data Values

The Data Value system reads or writes a single typed piece of entity persistent data (string, int, double, boolean, or uuid) — either a literal, or resolved from an entity's data at execution time. It is the non-numeric counterpart to [[Scaling]]: Scaling only ever produces a `double`; Data Values carry an explicit `type` and can also resolve a `uuid` or a `string`.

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
| `owner` | uuid | The entity's owner, resolved as `OwnableEntity.getOwnerUUID()` (tamed animals, mod summonables) falling back to the `creraces:servant_of` tag. Reads the stored UUID directly — works even if the owner is offline or in another dimension. |
| `entity_type` | string | The entity's registry id (e.g. `minecraft:zombie`). |
| `name` | string | The entity's display name. |

---

## Type Coercion

Reading a persistent-data `key` interprets the stored NBT according to the declared `type` (`getString`/`getInt`/`getDouble`/`getBoolean`, or a UUID-aware read for `type: uuid` that accepts both NBT encodings below). Reading a `property` coerces its natural type to the declared `type` (e.g. `property: owner` with `type: string` stringifies the UUID).

## Persistent Data Keys In Use

| Key | Type | Meaning |
| :--- | :--- | :--- |
| `creraces:servant_of` | uuid | Owned by this player — used for both living servants and their Remains. |
| `creraces:stored_entity` | string | The entity type Remains restore to when raised. |
| `creraces:source` | uuid (stored as a String tag) | Attribution for a handful of DoT effects (rat venom, boiling, bleeding). Still readable as `type: uuid` — the uuid read accepts both NBT encodings. |

---
*For write access to these keys, see [[Actions]]'s `modify_entity_data`, `summon_entity`'s `tag_data` and `place_block`'s `data`. For read access as a condition, see [[Conditions]]'s `entity_data` and `block_data`. Player flags such as small build are read with the `flag` condition, not here.*
