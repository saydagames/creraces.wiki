# Creating Your First Ability

This guide builds Blink, a short teleport, then a toggled ability. Each step links to its full reference.

---

## 1. The File

Abilities live in a datapack at `data/<namespace>/abilities/<name>.json`. This one is `data/mypack/abilities/blink.json`, the ability `mypack:blink`:

```json
{
  "creraces:name": { "text": "Blink" },
  "creraces:type": "ACTIVE",
  "creraces:icon": "minecraft:ender_pearl",
  "creraces:cooldown": 100,
  "creraces:cost": 20,
  "creraces:actions": [
    {
      "type": "creraces:teleport",
      "position": { "from": "look", "range": 12, "adjacent": true },
      "safety": "up"
    },
    { "type": "creraces:play_sound", "sound": "minecraft:entity.enderman.teleport" }
  ]
}
```

- `creraces:cost` comes out of the race's resource (`creraces:resource_type`), and `creraces:cooldown` is in ticks.
- The `look` [position](Positions) is the block under the crosshair; `adjacent` takes the air in front of it.
- Run `/reload` and `/creraces grant @s mypack:blink` to try it.

All ability fields are in [[Abilities]].

---

## 2. How the Actions Run

[[Actions]] run in order. If one fails, the rest are skipped and **no cost or cooldown is charged**: here, looking at the sky leaves `look` without a block, so the teleport fails and Blink costs nothing. Use this to make an ability refuse instead of wasting its cost, or end a branch with `creraces:cancel` on purpose.

---

## 3. A Requirement

`creraces:condition` must hold for the ability to fire, and `creraces:condition_fail_message` says why it didn't (a lang key; plain text shows as written):

```json
"creraces:condition": { "type": "creraces:on_ground" },
"creraces:condition_fail_message": "Blink needs solid ground."
```

Every test is in [[Conditions]].

---

## 4. A Toggle

A toggle flips the ability's own state; a race trait then reads that state. `mypack:night_sight`:

```json
{
  "creraces:name": { "text": "Night Sight" },
  "creraces:type": "ACTIVE",
  "creraces:icon": "minecraft:spider_eye",
  "creraces:persistent": true,
  "creraces:actions": [
    { "type": "creraces:toggle_state", "state": "self" }
  ]
}
```

`self` is the ability's own ID, so the state is `mypack:night_sight`. In the race:

```json
"senses": [
  {
    "type": "creraces:keep_effect",
    "effect": "minecraft:night_vision",
    "condition": { "type": "creraces:compare", "value": "state:mypack:night_sight", "to": 1 }
  }
]
```

`creraces:persistent` keeps the toggle through death, and the ability's slot shows a green border while its state is above `0`. States are explained in [World States](World-States#player-states-state).

---

## 5. Giving It to Players

- **From the start**: list it in a race's `creraces:starting_abilities`.
- **By research**: write a [research recipe](Research#research-recipes); the scroll it makes teaches the ability. `creraces:race` limits which races can learn it.
- **For testing**: `/creraces grant <player> <ability>`.

To show a charge, a counter or a cooldown on the HUD, add [HUD overlay bars](Abilities#hud-overlay-bars).
