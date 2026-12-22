# Creating Your First Race

This guide builds a small race, the Gnome, one step at a time. Each step links to its full reference.

---

## 1. The File

Races live in a datapack at `data/<namespace>/races/<name>.json`. This one is `data/mypack/races/gnome.json`, the race `mypack:gnome`. A name is all a race needs:

```json
{
  "creraces:name": { "text": "Gnome" }
}
```

`creraces:name` takes a lang key (from a resource pack's `en_us.json`) or a text component. Run `/reload`, then pick the race in the race menu or use `/creraces setrace @s mypack:gnome`. An unzipped datapack picks up every later edit on `/reload` too.

---

## 2. Size, Stats and a Resource

```json
"creraces:scale": { "base": 0.5 },
"creraces:resource_type": "MANA",
"creraces:base_ap": 10
```

- `creraces:scale` resizes the player through Pehkui; each part can follow a state or stat. See [Pehkui Scale Fields](Scaling#pehkui-scale-fields-creracesscale).
- `creraces:resource_type` is what abilities spend: `MANA`, `ENERGY`, `GRIT`, `RAGE`, `SOUL` or `NONE`.
- `creraces:base_ap` and its siblings set the starting stats. See [Race JSON Base Stats](Attributes#race-json-base-stats).

---

## 3. Passives

Passives are plain fields at the root of the file:

```json
"creraces:immune_to_damage": ["minecraft:fall"],
"creraces:can_tinker": true
```

Every one is listed in [[Passives]].

---

## 4. Traits

Any root key without a `:` is a category: a list of [[Traits]] under a name you choose. This one lowers the Gnome's health and slows whatever it hits:

```json
"gnome": [
  {
    "id": "gnome_health",
    "type": "creraces:attribute_modifier",
    "attribute": "minecraft:generic.max_health",
    "value": -6
  },
  {
    "type": "creraces:on_hit",
    "cooldown": 40,
    "actions": [
      { "type": "creraces:apply_effect", "effect": "minecraft:slowness", "duration": 40 }
    ]
  }
]
```

In `on_hit` the creature hit is the target, so `apply_effect` lands on it. Traits run [[Actions]] and check [[Conditions]], and any number in them can be a [[Scaling]] value.

---

## 5. Abilities

```json
"creraces:starting_abilities": ["creraces:dash", "mypack:blink"]
```

Starting abilities fill the slots from `A1`. To make `mypack:blink`, see [[Creating-Your-First-Ability]].

---

## 6. Building on Another Race

`creraces:parent_races` copies another race, and the child's own fields add to or replace the parent's:

```json
"creraces:parent_races": ["creraces:fairy"]
```

A parent with `"creraces:selectable": false` is hidden from the menu, which makes it a template for several races. See [Logic & Inheritance](Races#logic--inheritance).

---

## 7. Looks and Menu Placement

`creraces:icon`, `creraces:portrait`, `creraces:splash`, `creraces:index` and `creraces:difficulty` set how the race appears in the menu, and `creraces:customization` adds choices to the Mirror ([[Customization]]). All race fields are in [[Races]].

---

## The Whole File

```json
{
  "creraces:name": { "text": "Gnome" },
  "creraces:scale": { "base": 0.5 },
  "creraces:resource_type": "MANA",
  "creraces:base_ap": 10,
  "creraces:immune_to_damage": ["minecraft:fall"],
  "creraces:can_tinker": true,
  "creraces:starting_abilities": ["creraces:dash", "mypack:blink"],
  "gnome": [
    {
      "id": "gnome_health",
      "type": "creraces:attribute_modifier",
      "attribute": "minecraft:generic.max_health",
      "value": -6
    },
    {
      "type": "creraces:on_hit",
      "cooldown": 40,
      "actions": [
        { "type": "creraces:apply_effect", "effect": "minecraft:slowness", "duration": 40 }
      ]
    }
  ]
}
```

To let players reach the race through a ritual, give it a [Runic Ritual recipe](Research#runic-ritual-recipes).
