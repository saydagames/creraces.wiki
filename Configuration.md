# Global Configuration

In the CreRaces configuration, there are various limits that can be enacted upon the CreRaces engine and its modular actions to ensure server stability and world safety.

## Configuration Files
The configuration is automatically generated on the first run and can be found at:
- **Forge**: `config/creraces-common.toml`
- **Fabric**: `config/creraces-common.json`

---

## Safety & Limits

These settings prevent abilities from causing excessive world damage or server lag.

### `REMOVE_BLOCK_HARDNESS_LIMIT`
- **Default**: `-1.0` (Unrestricted)
- **Description**: Sets the maximum hardness of blocks the `creraces:break_blocks` action can break.
- **Logic**:
    - If set to `-1.0`, there is no hardness limit. Indestructible blocks (`hardness < 0`, e.g. Bedrock) are always protected.
    - If set to a positive value (e.g., `50.0`), only blocks with `0 <= hardness <= limit` can be broken.
- **Override**: `"bypass": true` on the action ignores both the limit and the protection.

### `BREAK_BLOCKS_MAX_RADIUS`
- **Default**: `-1` (Unrestricted)
- **Description**: Caps the maximum radius allowed for the `creraces:break_blocks` action.

### `AOE_MAX_RADIUS`
- **Default**: `-1` (Unrestricted)
- **Description**: Caps the radius of area searches: `aoe`, `beam` (width), `recall_projectiles` and the `has_entities` condition.

### `BEAM_MAX_LENGTH`
- **Default**: `-1` (Unrestricted)
- **Description**: Caps the maximum length for visual beams and their associated effects.

### `MAX_RAT_TUNNELS`
- **Default**: `1`
- **Description**: Caps the maximum number of active tunnel pairs a Ratkin can have. Each pair consists of two holes.

### `TURRET_LIMIT`
- **Default**: `3`
- **Description**: How many Goblin turrets (basic, advanced and mad together) one player may have standing at once, counted across loaded worlds. Config key: `turret_limit`.

---

## Performance

### `DELAY_ACTION_MAX_TICKS`
- **Default**: `-1` (Unrestricted)
- **Description**: Caps the maximum wait time for `creraces:delay` actions to prevent extremely long-running background tasks.

### `ENTITY_DATA_KEY_MAX_LENGTH`
- **Default**: `64`
- **Description**: Caps the string length of NBT keys used in entity data modification. Set to `-1` to disable.

### Scaling Integration
Configuration fields can be read dynamically by the engine using the `config:` prefix. See **[[Scaling#configuration-values-config]]** for usage details.

---

## Gameplay Tuning

### `GIVE_ITEM_MAX_COUNT`
- **Default**: `-1` (Unrestricted)
- **Description**: Caps the maximum stack count for the `creraces:give_item` action.

### `MASS_SUMMON_MAX_COUNT`
- **Default**: `-1` (Unrestricted)
- **Description**: Caps the `count` of a single `creraces:summon_entity` action.

---

## Gameplay Tuning (cont.)

### `ABILITY_HASTE_CAP`
- **Default**: `40.0`
- **Description**: The maximum percentage reduction for ability cooldowns. 40.0 = 40% reduction. Values above 100 have no further effect.

### `FORCED_SELECTION`
- **Default**: `true`
- **Description**: If `true`, players who have not chosen a race get the race menu until they pick one. Esc opens the pause menu, so they can still save and quit. If `false`, a player without a race still gets the lasting effects of globals and item powers: `on_tick`, attribute modifiers, passives, aquatic movement, `on_power_gained`/`on_power_lost` and HUD bars.

### `DOUBLE_JUMP_COOLDOWN_TICKS`
- **Default**: `10`
- **Description**: Ticks a player must wait after using a double jump before they can use it again.

### `RACIAL_AD_MULTIPLIER`
- **Default**: `0.002`
- **Description**: Multiplier applied to the race's base AD stat when computing attack damage contributions.

### `RESOURCE_DECAY_GRACE_PERIOD`
- **Default**: `400` (ticks)
- **Description**: Ticks after joining before resource decay begins, preventing punishing early-login drain.

### `COIN_DROP_ENABLED`
- **Default**: `true`
- **Description**: Whether currency (Penny) drops are enabled on entity death.

### `MAX_SOUL`
- **Default**: `9.0`
- **Description**: Maximum value of the Soul resource type.

### `ORIGINS_BRIDGE_ENABLED`
- **Default**: `true`
- **Description**: Turns Origins addons into CreRaces races (see [[Races#3-origins-addons]]). Off disables the whole Origins compatibility, even with addons installed. It also stays off while Origins itself is installed. Takes effect on the next world load.

### `ORIGINS_BUILTINS_ALWAYS_SHOWN`
- **Default**: `false`
- **Description**: Offers Origins' own origins (Avian, Merling...) whenever an Origins addon is installed. Off, only those an addon's layer files name are offered; CreRaces' Human always is. Read on each data reload.

### `BUILTIN_RACES_ENABLED`
- **Default**: `true`
- **Description**: Loads the races CreRaces ships with. Off leaves only datapack races, for packs with races of their own. Each built-in race still exactly as shipped becomes `creraces:parent_only` (see [[Races]]), so a datapack race can list it in `creraces:parent_races` to make its own version, and a datapack that replaces a built-in race's file keeps it loaded. Read on each data reload.

### `DISABLED_RACES`
- **Default**: `[]`
- **Description**: Race ids that never load, whether built-in, datapack or Origins (e.g. `creraces:fairy`). Each becomes `creraces:parent_only`, so other races can still list it in `creraces:parent_races`, and its sub-races stand on their own unless listed too. Read on each data reload.

### `POSSESSION_ENABLED`
- **Default**: `true`
- **Description**: Whether spirits can possess anything at all. Off also ends every possession under way.

### `POSSESS_PLAYERS`
- **Default**: `true`
- **Description**: Whether spirits can possess other players, and not only mobs.

### `RITUAL_ENABLED`
- **Default**: `true`
- **Description**: Whether a ritual circle's Runic Control Panel can turn players into another race (see [[Research#runic-ritual-recipes]]).

---

## Resource Defaults

Default maximum values for each resource pool:

| Config Key | Default | Resource |
| :--- | :--- | :--- |
| `DEFAULT_MAX_MANA` | `500.0` | Mana |
| `DEFAULT_MAX_ENERGY` | `200.0` | Energy |
| `DEFAULT_MAX_RAGE` | `100.0` | Rage |
| `DEFAULT_MAX_GRIT` | `100.0` | Grit |

---

## Passive System

### `PASSIVE_EXECUTION_INTERVAL`
- **Default**: `20` (ticks)
- **Description**: How often passive traits run their tick logic.

### `PASSIVE_EFFECT_BUFFER_TICKS`
- **Default**: `20`
- **Description**: How far ahead passive effects are pre-applied to prevent flickering.

### `PASSIVE_DEFAULT_MAX_FOOD`
- **Default**: `20`
- **Description**: Default food cap used by `creraces:fixed_hunger` and related passives.

### `PASSIVE_DEFAULT_MAX_SATURATION`
- **Default**: `20.0`
- **Description**: Default saturation cap used by hunger passives.

---

## Sunlight System

### `SUNLIGHT_EQUIPMENT_BREAK_CHANCE`
- **Default**: `0.01` (1%)
- **Description**: Per-tick probability that a sun-exposed helmet loses durability for races with `creraces:burns_in_sunlight`.

### `SUNLIGHT_BURN_SECONDS`
- **Default**: `5`
- **Description**: Duration in seconds of the fire applied each burn interval.

---

## Social & Teams

### `RACE_SOCIAL_DEFENSE_RANGE`
- **Default**: `16.0`
- **Description**: Radius in blocks within which social allies defend the player.

### `NETWORK_TEAM_NAME_MAX_LEN`
- **Default**: `16`
- **Description**: Maximum character length for team names.

### `TEAM_MAX_SIZE`
- **Default**: `16`
- **Description**: Maximum number of players per team. `-1` for unlimited.

---

## MiniBuild (Mini Blocks)

Controls mini-block placement and crafting.

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `MINI_BUILD_ENABLED` | `true` | Master toggle for mini-block building. |
| `MINI_BUILD_REQUIRES_LEARNED` | `true` | Only mini players (a mini race, the `mini` flag, or a size potion at Mini size) and those with the `mini_build` ability use and build mini blocks. Off, everyone may. |
| `MINI_PLACE_BLACKLIST` | `[]` | Block IDs that can't be placed as mini blocks. |
| `MINI_CRAFTING_DISTANCE_SQR` | `64.0` | Squared block distance from mini-crafting table. |
| `MINI_PLACEMENT_SPAM_THRESHOLD_MS` | `50` ms | Minimum time between consecutive placements. |
| `MINI_BLOCK_REACH_MARGIN` | `1.5` | Extra reach margin for mini players. |
| `MINI_BLOCK_WATER_RESISTANT` | `true` | Mini blocks aren't destroyed by water flow, and flowing mini water or lava doesn't wash mini blocks away. |
| `MINI_BREAK_DROPS_ITEMS` | `true` | Broken mini blocks drop their items at the slot. Off, the items go straight into the breaker's inventory. |
| `MINI_RESPECT_HARDNESS` | `true` | Unbreakable mini blocks can't be mined, explosions break slots one by one by their blast resistance, and a TNT primed in a slot goes off at a quarter of the power. Off, a blast takes whole mini blocks. |
| `MINI_TIMED_MINING` | `true` | Mining a mini block takes as long as its hardness and the held tool make it, drops nothing without the right tool, and wears the tool. Off, a mini block breaks on the first hit. The server sends its setting to clients. |
| `MINI_MINING_TIME_MULTIPLIER` | `1.0` | Timed mining's duration against the full-size block's (0.01–100). |
| `MINI_TOOL_WEAR` | `1.0` | Durability lost per mini block mined (0–64); a fraction is a chance, so `0.25` is a point every 4 blocks on average. |
| `MINI_SILK_TOUCH` | `false` | Mined mini blocks give themselves back, as with silk touch. Off, they drop their loot for the held tool (stone gives cobblestone, ores raw ore and experience). |
| `MINI_BLOCK_LIGHT_PER_TORCH` | `5` | Real light a mini block gives the blocks around it, per light-giving slot. Slots themselves are lit slot by slot, as full-size blocks are. |
| `MINI_BLOCK_MAX_LIGHT` | `15` | Most real light one mini block gives off. |
| `SLOT_FACE_SHADING` | `true` | Mini and large blocks shade their faces as real blocks do (tops brightest, bottoms darkest). Off, they're lit as block entities are. Client-side. |
| `SLOT_CORNER_SHADING` | `true` | Mini and large blocks get vanilla's smooth lighting (needs smooth lighting on): corners darkened by the blocks around them, light blended across each face. Shadows follow the real block grid: one across each whole large block face, and a mini block's outer sides shaded as a real block's are. Costs a little each time one is redrawn. Client-side. |
| `MINI_MODEL_CACHE_SIZE` | `128` | Max cached mini-block model entries. |

---

## Large Build (Large Blocks)

Controls large-block placement: one block grown over a 2×2×2 cell.

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `LARGE_BUILD_ENABLED` | `true` | Master toggle for large-block building. |
| `LARGE_BUILD_REQUIRES_LEARNED` | `true` | Only large players (a large race, the `large` flag, or a size potion at Large size) and those with the `large_build` ability use and build large blocks. Off, everyone may. |
| `LARGE_PLACE_BLACKLIST` | `[]` | Block IDs that can't be placed as large blocks. |
| `LARGE_BUILD_DIMENSION_BLACKLIST` | `[]` | Dimension IDs where large blocks can't be placed. |
| `LARGE_RESPECT_HARDNESS` | `true` | Unbreakable large blocks can't be mined, and a large block stands up to blasts as its block does. |
| `LARGE_TIMED_MINING` | `true` | Mining a large block takes as long as its block, drops nothing without the right tool, and wears the tool. Off, it breaks on the first hit. The server sends its setting to clients. |
| `LARGE_MINING_TIME_MULTIPLIER` | `1.0` | Timed mining's duration against the full-size block's (0.01–100). |
| `LARGE_TOOL_WEAR` | `1.0` | Durability lost per large block mined (0–64). |
| `LARGE_SILK_TOUCH` | `false` | Mined large blocks give themselves back. Off, they drop their block's loot for the held tool. |
| `LARGE_LIGHT_SPREAD` | `true` | A large block's light spreads at its size, a level fainter per 2-block cell, so a large torch lights twice as far. Off, it lights as its real-size block would. The server sends its setting to clients. |

---

## Pocket Dimension

Controls the Dryad pocket dimension system.

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `ACTION_DEFAULT_POCKET_DIM` | `"creraces:pocket"` | Dimension ID used for pocket entries. |
| `ACTION_DEFAULT_POCKET_STRUCTURE` | `"creraces:dryad_box_1"` | Default structure placed for new pockets. |
| `ACTION_DEFAULT_POCKET_SPAWN_X_OFFSET` | `6.5` | X spawn offset inside the pocket structure. |
| `ACTION_DEFAULT_POCKET_SPAWN_Y_OFFSET` | `2.0` | Y spawn offset inside the pocket structure. |
| `ACTION_DEFAULT_POCKET_SPAWN_Z_OFFSET` | `6.5` | Z spawn offset inside the pocket structure. |
| `POCKET_DIM_SPACING` | `1000.0` | Horizontal distance between pocket plots. |
| `POCKET_DIM_Y` | `100.0` | Y-level where pocket structures are placed. |
| `POCKET_BOUNDARY` | `450.0` | Boundary radius around each pocket plot. |
| `POCKET_EXPANSION_LIMIT` | `8` | Max number of expansion slots. |
| `POCKET_EXPANSION_COST` | `200.0` | Resource cost per expansion. |
| `POCKET_INVITE_MAX` | `-1` | Max invited players. `-1` for unlimited. |

---

## Entity Stats

Fine-tune the stats for mod-specific entities.

### Feather Entity
| Config Key | Default |
| :--- | :--- |
| `ENTITY_FEATHER_DAMAGE` | `2.0` |
| `ENTITY_FEATHER_GRAVITY` | `0.05` |

### Poison Emitter
| Config Key | Default |
| :--- | :--- |
| `ENTITY_POISON_EMITTER_HEALTH` | `16.0` |
| `ENTITY_POISON_EMITTER_ARMOR` | `16.0` |
| `ENTITY_POISON_EMITTER_FOLLOW_RANGE` | `16.0` |
| `ENTITY_POISON_EMITTER_KNOCKBACK_RES` | `1.0` |
| `ENTITY_POISON_EMITTER_MOBILE_MAX_HEALTH` | `16.0` |
| `ENTITY_POISON_EMITTER_MOBILE_MOVEMENT_SPEED` | `0.35` |
| `ENTITY_POISON_EMITTER_RADIUS` | `5.5` |
| `ENTITY_POISON_EMITTER_LIFETIME_TICKS` | `2400` (2 min) |

### Tornado
| Config Key | Default |
| :--- | :--- |
| `ENTITY_TORNADO_HEALTH` | `20.0` |
| `ENTITY_TORNADO_ARMOR` | `5.0` |
| `ENTITY_TORNADO_ATTACK_DAMAGE` | `3.0` |
| `ENTITY_TORNADO_FLYING_SPEED` | `0.1` |
| `ENTITY_TORNADO_MOVEMENT_SPEED` | `0.3` |
| `ENTITY_TORNADO_LIFETIME_TICKS` | `2400` (2 min) |
| `ENTITY_TORNADO_RADIUS` | `2.5` |
| `ENTITY_TORNADO_DIZZINESS_DURATION` | `60` ticks |
| `ENTITY_TORNADO_PULL_FORCE` | `0.05` |
| `ENTITY_TORNADO_FOLLOW_RANGE` | `16.0` |

### Troll Pillar
| Config Key | Default |
| :--- | :--- |
| `ENTITY_TROLL_PILLAR_MAX_HEALTH` | `40.0` |
| `ENTITY_TROLL_PILLAR_ARMOR` | `10.0` |
| `ENTITY_TROLL_PILLAR_FOLLOW_RANGE` | `16.0` |
| `ENTITY_TROLL_PILLAR_KNOCKBACK_RES` | `1.0` |
| `ENTITY_TROLL_PILLAR_CURSE_RADIUS` | `5.0` |
| `ENTITY_TROLL_PILLAR_PULSE_INTERVAL` | `20` ticks |
| `ENTITY_TROLL_PILLAR_CURSE_DURATION` | `100` ticks |
| `ENTITY_TROLL_PILLAR_LIFETIME_TICKS` | `600` ticks |

### Remains (Undead Corpse)
| Config Key | Default |
| :--- | :--- |
| `REMAINS_HEALTH` | `10.0` |
| `REMAINS_DECAY_TIME` | `1200` ticks (1 min) |
| `MAX_BODIES` | `15`. Most bodies a player can split off at once; a race's `max_parts` can only lower it. |

---

## Potion Effect Scaling

Per-tick damage scaling for custom DoT effects:

| Config Key | Default | Effect |
| :--- | :--- | :--- |
| `RAT_VENOM_SCALING` | `0.05` | Damage per tick per AP point for Rat Venom. |
| `BOILING_SCALING` | `≈0.01667` (5/300) | Damage per tick for Boiling. |
| `BLEEDING_SCALING` | `≈0.01` (3/300) | Damage per tick for Bleeding. |

---

## Visual & UI

### `VISUAL_SYNC_DISTANCE`
- **Default**: `64`
- **Description**: Block radius within which cosmetic addons are synced to other players.

### `SAG_WINGS`
- **Default**: `true`
- **Description**: Whether rain soaks fairy wings (`creraces:soggy`) as well as water. Read from race JSON as `config:SAG_WINGS`.

### `GSTATE_ENABLED`
- **Default**: `true`
- **Description**: Master toggle for the gender-state (gstate) system.

### `RACE_ADDONS_ENABLED`
- **Default**: `true`
- **Description**: Master toggle for race cosmetic addons (body parts, etc.).

### `RACE_OVERLAYS_ENABLED`
- **Default**: `true`
- **Description**: Enables HUD overlay rendering for race states.

### `RACE_OVERLAY_OFFSET_X` / `RACE_OVERLAY_OFFSET_Y`
- **Default**: `0`
- **Description**: Pixel offset for the race HUD overlay position.

### `ENGINE_POPUPS_ENABLED`
- **Default**: `true`
- **Description**: Enables engine-driven pop-up notifications (e.g., level-up, state change).

---

## Spirit System

### `SPIRIT_SPAWN_CHECK_RADIUS`
- **Default**: `16`
- **Description**: Block radius used when checking for nearby spirits during Spirit Realm spawning.

---

## Remote Documentation

Controls the in-game wiki documentation fetcher.

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `WIKI_BASE_URL` | `"https://creraces.wiki.gg"` | Base URL for wiki pages. |
| `WIKI_API_BASE` | `"https://creraces.wiki.gg"` | Base URL for wiki API requests. |
| `WIKI_PAGE_PATH` | `"wiki"` | URL path segment for wiki pages. |
| `WIKI_ABILITY_NAMESPACE` | `"Ability"` | Namespace prefix for ability wiki pages. |
| `DOC_CACHE_DIR` | `"creraces/cache"` | Directory (relative to config folder) for cached wiki docs. |
| `DOC_CACHE_FILENAME` | `"wiki_docs.json"` | Filename for the doc cache. |
| `DOC_FETCH_TIMEOUT_SECONDS` | `10` | HTTP timeout for wiki fetches. |
| `DISABLE_REMOTE_DOCS` | `false` | Set `true` to fully disable remote documentation fetching. |

---

## Customization

### `CUSTOMIZATION_VALUE_MAX_LENGTH`
- **Default**: `128`
- **Description**: Maximum character length for customization variable values.

---

## Developer

### `DEVELOPER_RESOURCE_PATH`
- **Default**: `""` (disabled)
- **Description**: If set, the engine loads race and ability JSONs from this local filesystem path instead of datapacks. For development only.

---

## MiniBuild — Additional Keys

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `MINI_BUILD_DIMENSION_BLACKLIST` | `["creraces:fairy_realm"]` | List of dimension IDs where mini-block building is disabled. |

---

## Fairy Realm

Controls the Fairy Realm dimension boundary.

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `FAIRY_REALM_BORDER_SIZE` | `1000` | World-border size (in blocks) of the Fairy Realm dimension. |
| `VEILWOOD_FOREST_ENABLED` | `true` | Generates the Veilwood Forest overworld biome. Requires TerraBlender. |
| `FAIRY_SOURCE_PICKUP_ENABLED` | `false` | Lets buckets pick up Fairy Source. |
| `FAIRY_SOURCE_CONVERSION_ENABLED` | `false` | Lets Fairy Source form a new source block between two sources, like water's `waterSourceConversion`. |

---

## Essence

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `ESSENCE_VORTEX_WORLDGEN_ENABLED` | `true` | Lets essence vortex structures generate in the world. |
| `ESSENCE_VORTEX_CONVERSION_ENABLED` | `true` | Right-clicking an essence vortex with a shard converts it to that shard's essence type. |

Vortexes generate in every dimension. Files in `data/<namespace>/worldgen/vortex_blacklist/` limit which essences each dimension gets; a dimension listed with `[]` gets none, and one no file lists gets all of them. Lists for the same dimension add up across files.

```json
{ "minecraft:the_end": ["void", "arcane", "time", "dark"], "creraces:fairy_realm": [] }
```

---

## Social & Teams — Additional Keys

### `TEAM_REQUIRE_SAME_RACE`
- **Default**: `false`
- **Description**: If `true`, all members of a team must belong to the same race.

---

## HUD Layout

Fine-grained pixel positions and layout options for the race HUD. These values are editable in-game via the HUD Editor and are saved back to the config automatically.

| Config Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `HUD_ANCHOR_X` | Integer | `-12` | X pixel offset of the HUD anchor point from the screen edge. |
| `HUD_ANCHOR_Y` | Integer | `-9` | Y pixel offset of the HUD anchor point from the screen edge. |
| `HUD_PORTRAIT_X` | Integer | `14` | X offset of the race portrait within the HUD anchor. |
| `HUD_PORTRAIT_Y` | Integer | `13` | Y offset of the race portrait within the HUD anchor. |
| `HUD_ABILITIES_X` | Integer | `54` | X offset of the ability slot row/column within the HUD anchor. |
| `HUD_ABILITIES_Y` | Integer | `17` | Y offset of the ability slot row/column within the HUD anchor. |
| `HUD_BARS_X` | Integer | `16` | X offset of the resource-bar stack within the HUD anchor. |
| `HUD_BARS_Y` | Integer | `62` | Y offset of the resource-bar stack within the HUD anchor. |
| `BAR_LABEL_MODE` | String | `"name_value"` | Controls what text appears on resource bars. Options: `"name_value"`, `"name"`, `"value"`, `"none"`. |
| `BAR_SHOW_SECONDS` | Boolean | `true` | When `true`, cooldown bars display the remaining time in seconds. |
| `HUD_BARS_GROW_UP` | Boolean | `false` | When `true`, additional resource bars stack upward instead of downward. |
| `HUD_ABILITIES_VERTICAL` | Boolean | `false` | When `true`, ability slots are arranged in a vertical column. |
| `HUD_SLOT_LABEL_SIDE` | String | `"below"` | Side of the ability slot where the keybind label is rendered. Options: `"below"`, `"above"`, `"left"`, `"right"`. |
| `HUD_SCALE` | Double | `1.0` | Uniform scale multiplier applied to the entire race HUD. |

---

## Territory

Controls the chunk-based territory claiming system.

| Config Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `TERRITORY_DEFAULT_CLAIM_RADIUS` | Integer | `1` | Chunk radius claimed around the target chunk when a player claims territory (1 = a 3x3 area). |
| `TERRITORY_MAX_NODES_PER_PLAYER` | Integer | `-1` | Maximum number of territory nodes a single player may own. `-1` for unlimited. |
| `TERRITORY_INTER_RACE_BLOCKING` | Boolean | `true` | When `true`, players cannot claim chunks already owned by a member of a different race. |
| `TERRITORY_MAP_CLAIM_MAX_DISTANCE` | Integer | `256` | Maximum chunk-distance from the player when claiming via the territory map. `-1` disables the check. |
| `TERRITORY_CLAIM_COST_PER_CHUNK` | Integer | `200` | Coin cost deducted per chunk when claiming territory through the map. `0` = free. |
| `TERRITORY_ENTRY_MESSAGES` | Boolean | `true` | Show actionbar messages when a player enters or leaves claimed territory. |

---

## Quest

| Config Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `KEEP_QUEST_ITEMS` | Boolean | `false` | When `false`, items credited toward a collect-item quest objective are removed from the player's inventory as they're tracked, instead of being left in place. |

---

## Spellcrafting

See [[Spellcrafting]]. Pools are `AREA`, `STRENGTH`, `DURATION`, `TIME`, `MANA` and `ORIGIN`.

| Config Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `SPELL_LEVELING_ENABLED` | Boolean | `true` | When `false`, players keep the starting pools and their spellcasting never levels up. |
| `SPELL_MAX_LEVEL` | Integer | `100` | The highest spellcasting level. |
| `SPELL_PRESTIGE_INTERVAL` | Integer | `10` | Every this many levels a spell may hold one more area and one more function. |
| `SPELL_MAX_COMPONENTS` | Integer | `4` | The most areas, and the most functions, one spell can ever hold. |
| `SPELL_XP_BASE` | Double | `100` | Spellcasting XP needed for the first level-up. |
| `SPELL_XP_GROWTH` | Double | `1.15` | Each level needs this many times the XP of the one before. |
| `SPELL_XP_PER_MANA` | Double | `1` | Spellcasting XP gained per point of mana a cast spends. |
| `SPELL_MAX_KNOWN` | Integer | `12` | How many spells a player can know at once. |
| `SPELL_INCANTATION_RANGE` | Integer | `32` | How far a spoken incantation carries in chat, in blocks. `-1` reaches everyone. |
| `SPELL_MAX_PARTICLES` | Integer | `3` | The most particles a spell's design can list, `0` to `6`. |
| `SPELL_MAX_SOUNDS` | Integer | `2` | The most sounds a spell's design can list, `0` to `6`. |
| `UNSTABLE_CHALK` | Boolean | `true` | Chalk lines rub out once the block under them is gone. Turn off to let builders leave lines in the air. |
| `SPELL_POOL_START_<POOL>` | Integer | `5` | Points a player starts with in that pool. |
| `SPELL_POOL_MAX_<POOL>` | Integer | `50` | The most points that pool can hold. |

---

## Faith

See [[Races#faith]]. Races read these through `config:`, e.g. `config:faith_daily_decay`.

| Config Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `FAITH_AGE_MULTIPLIER` | Double | `0.1` | Extra prayer value per day of race age, for races that use it. |
| `FAITH_DAILY_DECAY` | Double | `1` | Faith lost at each sunrise the player is online for. |
| `FAITH_DEATH_LOSS` | Double | `0.1` | Share of faith lost on death. |
| `FAITH_SHRINE_RADIUS` | Integer | `32` | How far a donation box calls its owner's believers, in blocks. |
| `FAITH_SHRINE_SPACING` | Integer | `64` | How far apart one player's donation boxes must stand. |
| `FAITH_BELIEVERS_PER_SHRINE` | Integer | `-1` | Most prayers one box takes a day. `-1` for unlimited. |
| `FAITH_PRAYER_DIME_CHANCE` | Double | `0.1` | Chance a prayer leaves a dime in the box instead of a penny. |
| `FAITH_CONVERSION_CHANCE` | Double | `0.3` | Chance an Omamori converts a villager with no reputation toward the giver. |
| `FAITH_CONVERSION_REPUTATION_FACTOR` | Double | `0.01` | Added to that chance per point of the villager's reputation. |
| `FAITH_SPREAD_CHANCE` | Double | `0.05` | Chance a praying believer converts its nearest neighbour. |
| `FAITH_SPREAD_MIN_CONDITIONS` | Double | `0.75` | Living conditions a believer needs before it converts others. |
| `FAITH_OPINION_FACTOR` | Double | `0.005` | Share of a prayer gained or lost per point of the believer's opinion of its owner. |
| `FAITH_OPINION_RANGE` | Double | `0.5` | How far opinion can move a prayer either way (`0.5`: from half to one and a half). |
| `FAITH_RENOUNCE_OPINION` | Integer | `-100` | A believer whose opinion of its owner falls to this or lower gives up its faith. |
| `FAITH_INHERIT_CHANCE` | Double | `0.5` | Chance a villager baby with one believing parent shares its faith. With two, it takes one of theirs at random. |
| `FAITH_CROWDING_LIMIT` | Integer | `2` | Above this many others within 2 blocks, a believer's conditions are halved. |
| `FAITH_DEFAULT_CONDITIONS` | Double | `0.5` | Conditions for believers without home or job memories, such as modded villagers. |
| `FAITH_DONATION_DEVOTION` | Double | `0.5` | Prayers' worth of faith per coin of value donated (a penny is 1, a dime 10). |
| `FAITH_DONATION_DAILY_LIMIT` | Integer | `3` | Coins one player can donate to one box a day. |
| `FAITH_VISITOR_PRAYER_DEVOTION` | Double | `0.25` | Prayers' worth of faith from a visitor's free daily prayer. |
| `FAITH_BLESSING_EFFECTS` | List | Speed, Haste, Strength, ... | Effects a blessing picks from. |
| `FAITH_BLESSING_PENNY_SECONDS` | Integer | `240` | How long a penny's blessing lasts, give or take a quarter. |
| `FAITH_BLESSING_DIME_SECONDS` | Integer | `600` | How long a dime's blessing lasts, give or take a quarter. |
| `FAITH_BLESSING_DIME_AMPLIFIER` | Integer | `1` | Amplifier of a dime's blessing (`1` is level II). |
| `FAITH_RANK_INACTIVE_DAYS` | Integer | `14` | Players not seen for this many days don't count toward `race:faith_rank`. |
