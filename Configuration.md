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
- **Description**: If `true`, players who have not chosen a race get the race menu until they pick one. Esc opens the pause menu, so they can still save and quit.

### `RITUAL_MODE`
- **Default**: `2`
- **Description**: Controls the race-change ritual mechanic. `0` = disabled, `1` = simplified, `2` = full ritual required.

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

## MiniBuild (Micro Blocks)

Controls Tiny-race micro-block placement and crafting.

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `MINI_BUILD_ENABLED` | `true` | Master toggle for micro-block building. |
| `MINI_BUILD_REQUIRES_LEARNED` | `true` | Players must learn the ability before building. |
| `MINI_FURNACE_ENABLED` | `true` | Enables micro-furnace functionality. |
| `MINI_PLACE_WHITELIST_ENABLED` | `true` | Enforces the block placement whitelist. |
| `MINI_CRAFTING_DISTANCE_SQR` | `64.0` | Squared block distance from micro-crafting table. |
| `MINI_PLACEMENT_SPAM_THRESHOLD_MS` | `50` ms | Minimum time between consecutive placements. |
| `MINI_BLOCK_REACH_MARGIN` | `1.5` | Extra reach margin for tiny players. |
| `MINI_BLOCK_WATER_RESISTANT` | `true` | Micro-blocks are not destroyed by water flow. |
| `MICRO_BLOCK_LIGHT_PER_TORCH` | `5` | Light level emitted per micro-torch. |
| `MICRO_BLOCK_MAX_LIGHT` | `15` | Maximum light level a micro-light source can emit. |
| `MINI_MODEL_CACHE_SIZE` | `128` | Max cached micro-block model entries. |
| `MINI_DUMMY_CACHE_SIZE` | `32` | Max cached micro-block dummy entries. |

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
| `MINI_BUILD_DIMENSION_BLACKLIST` | `["creraces:fairy_realm"]` | List of dimension IDs where micro-block building is disabled. |
| `MINI_CAMPFIRE_ENABLED` | `true` | Enables micro-campfire functionality. |
| `MINI_BREWING_STAND_ENABLED` | `true` | Enables micro-brewing-stand functionality. |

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
| `SPELL_POOL_START_<POOL>` | Integer | `5` | Points a player starts with in that pool. |
| `SPELL_POOL_MAX_<POOL>` | Integer | `50` | The most points that pool can hold. |
