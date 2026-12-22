# Configuration

Server and client settings. Many of them cap what [[Actions]] may do. JSON can read any of them with `config:<KEY>` in a [Scaling](Scaling#configuration-values-config) value; the key isn't case-sensitive.

## Files
Generated on first run in `config/creraces/`: `creraces-common` (`.toml` on Forge and NeoForge, `.json` on Fabric), `creraces-client`, and the entity stats in `creraces-entities.toml` (Forge, NeoForge) or `creraces-balancing.json` (Fabric). Keys are written in lower case there, e.g. `TURRET_LIMIT` is `turret_limit`.

---

## Safety & Limits

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `REMOVE_BLOCK_HARDNESS_LIMIT` | `-1.0` | Hardest block `break_blocks` can break; `-1` is no limit. Unbreakable blocks are always safe. `"bypass": true` on the action ignores both. |
| `BREAK_BLOCKS_MAX_RADIUS` | `-1` | Largest `break_blocks` radius. |
| `AOE_MAX_RADIUS` | `-1` | Largest radius for `aoe`, `beam` (width), `recall_projectiles` and `has_entities`. |
| `BEAM_MAX_LENGTH` | `-1` | Longest `beam`. |
| `DELAY_ACTION_MAX_TICKS` | `-1` | Longest `delay`. |
| `GIVE_ITEM_MAX_COUNT` | `-1` | Most items one `give_item` gives. |
| `MASS_SUMMON_MAX_COUNT` | `-1` | Highest `count` on one `summon_entity`. |
| `ENTITY_DATA_KEY_MAX_LENGTH` | `64` | Longest `modify_entity_data` key; `-1` for no limit. |
| `CUSTOMIZATION_VALUE_MAX_LENGTH` | `128` | Longest customization value. |
| `MAX_RAT_TUNNELS` | `1` | Rat tunnel pairs one player may have. |
| `TURRET_LIMIT` | `3` | Goblin turrets one player may have standing at once. |
| `MAX_BODIES` | `15` | Most bodies a player can split off at once (`split_body`); a race's `max_parts` can only lower it. |

`-1` means no limit.

---

## Races & Gameplay

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `FORCED_SELECTION` | `true` | Players without a race get the race menu until they pick one. Off, globals and item powers still reach them (see [[Globals]]). |
| `BUILTIN_RACES_ENABLED` | `true` | Loads the races CreRaces ships with. Off, each built-in race becomes `creraces:parent_only`, so datapack races can still list it as a parent. Read on each data reload. |
| `DISABLED_RACES` | `[]` | Race IDs that never load (built-in, datapack or Origins). Each becomes `creraces:parent_only`. Read on each data reload. |
| `ORIGINS_BRIDGE_ENABLED` | `true` | Turns Origins addons into races (see [[Origins-Bridge]]). Stays off while Origins itself is installed. Takes effect on the next world load. |
| `ORIGINS_BUILTINS_ALWAYS_SHOWN` | `false` | Offers Origins' own origins whenever an addon is installed, not only those an addon's layers name. |
| `ABILITY_HASTE_CAP` | `40.0` | Most cooldown reduction from `creraces:ability_haste`, in percent. |
| `DOUBLE_JUMP_COOLDOWN_TICKS` | `10` | Ticks between double jumps. |
| `RACIAL_AD_MULTIPLIER` | `0.002` | Attack damage added per point of `creraces:attack_damage`. |
| `RESOURCE_DECAY_GRACE_PERIOD` | `400` | Ticks after joining before resources start to decay. |
| `COIN_DROP_ENABLED` | `true` | Creatures drop coins. |
| `MAX_SOUL` | `9.0` | Most Soul a player can hold. |
| `POSSESSION_ENABLED` | `true` | Spirits can possess. Off also ends every possession under way. |
| `POSSESS_PLAYERS` | `true` | Spirits can possess players, not only mobs. |
| `RITUAL_ENABLED` | `true` | Runic rituals can change a player's race (see [Runic Ritual Recipes](Research#runic-ritual-recipes)). |
| `KEEP_QUEST_ITEMS` | `false` | Items counted toward a collect quest stay in the inventory instead of being taken (see [[Quests]]). |
| `RACE_SOCIAL_DEFENSE_RANGE` | `16.0` | How far away `defended_by_entities` mobs come to help. |
| `TEAM_MAX_SIZE` | `16` | Most players in a team; `-1` for no limit. |
| `TEAM_REQUIRE_SAME_RACE` | `false` | Team members must share a race. |
| `NETWORK_TEAM_NAME_MAX_LEN` | `16` | Longest team name. |
| `SPIRIT_SPAWN_CHECK_RADIUS` | `16` | Radius checked for spirits when spawning in the Spirit Realm. |

### Resources

| Config Key | Default |
| :--- | :--- |
| `DEFAULT_MAX_MANA` | `500.0` |
| `DEFAULT_MAX_ENERGY` | `200.0` |
| `DEFAULT_MAX_RAGE` | `100.0` |
| `DEFAULT_MAX_GRIT` | `100.0` |

### Passives

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `PASSIVE_EXECUTION_INTERVAL` | `20` | Ticks between runs of `PASSIVE` and `INNATE` abilities. |
| `PASSIVE_EFFECT_BUFFER_TICKS` | `20` | Extra ticks given to effects passives keep up, so they don't flicker. |
| `PASSIVE_DEFAULT_MAX_FOOD` | `20` | Food cap used by `fixed_hunger`. |
| `PASSIVE_DEFAULT_MAX_SATURATION` | `20.0` | Saturation cap used by the hunger passives. |
| `SUNLIGHT_EQUIPMENT_BREAK_CHANCE` | `0.01` | Chance per tick that `burns_in_sunlight` wears the helmet. |
| `SUNLIGHT_BURN_SECONDS` | `5` | Seconds of fire from each sunlight burn. |
| `SAG_WINGS` | `true` | Rain soaks fairy wings as well as water. Read by the fairy JSON as `config:SAG_WINGS`. |

### Damage Over Time

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `RAT_VENOM_SCALING` | `0.05` | Rat Venom damage per tick per point of the applier's ability power. |
| `BOILING_SCALING` | `0.01667` | Boiling damage per tick. |
| `BLEEDING_SCALING` | `0.01` | Bleeding damage per tick. |

---

## Mini and Large Blocks

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `MINI_BUILD_ENABLED` / `LARGE_BUILD_ENABLED` | `true` | Mini / large building at all. |
| `MINI_BUILD_REQUIRES_LEARNED` / `LARGE_BUILD_REQUIRES_LEARNED` | `true` | Only mini (large) players and those with the `mini_build` (`large_build`) ability build them. Off, everyone may. |
| `MINI_PLACE_BLACKLIST` / `LARGE_PLACE_BLACKLIST` | `[]` | Block IDs that can't be placed at that size. |
| `MINI_BUILD_DIMENSION_BLACKLIST` / `LARGE_BUILD_DIMENSION_BLACKLIST` | `["creraces:fairy_realm"]` / `[]` | Dimensions where they can't be built. |
| `MINI_RESPECT_HARDNESS` / `LARGE_RESPECT_HARDNESS` | `true` | Unbreakable ones can't be mined, and blasts treat them as their block. |
| `MINI_TIMED_MINING` / `LARGE_TIMED_MINING` | `true` | Mining takes as long as for the real block, needs the right tool for drops and wears it. Off, they break at once. |
| `MINI_MINING_TIME_MULTIPLIER` / `LARGE_MINING_TIME_MULTIPLIER` | `1.0` | Mining time against the real block's (0.01–100). |
| `MINI_TOOL_WEAR` / `LARGE_TOOL_WEAR` | `1.0` | Durability lost per block mined (0–64); a fraction is a chance. |
| `MINI_SILK_TOUCH` / `LARGE_SILK_TOUCH` | `false` | Mined blocks drop themselves instead of their loot. |
| `MINI_BREAK_DROPS_ITEMS` | `true` | Broken mini blocks drop items; off, they go straight to the breaker. |
| `MINI_BLOCK_WATER_RESISTANT` | `true` | Flowing water and lava don't wash mini blocks away. |
| `MINI_BLOCK_LIGHT_PER_TORCH` / `MINI_BLOCK_MAX_LIGHT` | `5` / `15` | Light a mini block gives per lit slot, and at most. |
| `LARGE_LIGHT_SPREAD` | `true` | A large block's light reaches twice as far. |
| `MINI_CRAFTING_DISTANCE_SQR` | `64.0` | Squared reach to a mini crafting table. |
| `MINI_PLACEMENT_SPAM_THRESHOLD_MS` | `50` | Least time between placements, in ms. |
| `MINI_BLOCK_REACH_MARGIN` | `1.5` | Extra reach for mini players. |
| `SLOT_FACE_SHADING` / `SLOT_CORNER_SHADING` | `true` | Client: mini and large blocks shade like real blocks, and get smooth lighting. |
| `MINI_MODEL_CACHE_SIZE` | `128` | Client: cached mini block models. |

---

## World

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `FAIRY_REALM_BORDER_SIZE` | `1000` | World border of the Fairy Realm. |
| `VEILWOOD_FOREST_ENABLED` | `true` | Generates the Veilwood Forest biome (needs TerraBlender). |
| `FAIRY_SOURCE_PICKUP_ENABLED` | `false` | Buckets can pick up Fairy Source. |
| `FAIRY_SOURCE_CONVERSION_ENABLED` | `false` | Fairy Source forms new sources, as water does. |
| `ESSENCE_VORTEX_WORLDGEN_ENABLED` | `true` | Essence vortexes generate. |
| `ESSENCE_VORTEX_CONVERSION_ENABLED` | `true` | Using a shard on a vortex turns it to that essence. |

Vortexes generate in every dimension. Files in `data/<namespace>/worldgen/vortex_blacklist/` limit which essences each dimension gets: a dimension listed with `[]` gets none, one no file lists gets all. Lists for the same dimension add up across files.

```json
{ "minecraft:the_end": ["void", "arcane", "time", "dark"], "creraces:fairy_realm": [] }
```

### Pocket Dimension

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `ACTION_DEFAULT_POCKET_DIM` | `"creraces:pocket"` | Dimension `enter_pocket` uses. |
| `ACTION_DEFAULT_POCKET_STRUCTURE` | `"creraces:dryad_box_1"` | Structure placed in a new pocket. |
| `ACTION_DEFAULT_POCKET_SPAWN_X_OFFSET` / `_Y_OFFSET` / `_Z_OFFSET` | `6.5` / `2.0` / `6.5` | Arrival point in the structure. |
| `POCKET_DIM_SPACING` | `1000.0` | Distance between pockets. |
| `POCKET_DIM_Y` | `100.0` | Height pockets are placed at. |
| `POCKET_BOUNDARY` | `450.0` | Border radius around each pocket. |
| `POCKET_EXPANSION_LIMIT` | `8` | Most expansions. |
| `POCKET_EXPANSION_COST` | `200.0` | Cost of an expansion. |
| `POCKET_INVITE_MAX` | `-1` | Most invited players. |

### Territory

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `TERRITORY_DEFAULT_CLAIM_RADIUS` | `1` | Chunk radius of a claim (`1` is 3×3). |
| `TERRITORY_MAX_NODES_PER_PLAYER` | `-1` | Most nodes one player may own. |
| `TERRITORY_INTER_RACE_BLOCKING` | `true` | Chunks owned by another race can't be claimed. |
| `TERRITORY_MAP_CLAIM_MAX_DISTANCE` | `256` | Furthest a map claim can reach, in chunks; `-1` for no limit. |
| `TERRITORY_CLAIM_COST_PER_CHUNK` | `200` | Coins per chunk claimed on the map. |
| `TERRITORY_ENTRY_MESSAGES` | `true` | Messages on entering and leaving claimed land. |

---

## Spellcrafting

See [[Spellcrafting]]. Pools are `AREA`, `STRENGTH`, `DURATION`, `TIME`, `MANA` and `ORIGIN`.

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `SPELL_LEVELING_ENABLED` | `true` | Spellcasting levels up. Off, players keep the starting pools. |
| `SPELL_MAX_LEVEL` | `100` | Highest spellcasting level. |
| `SPELL_PRESTIGE_INTERVAL` | `10` | Levels between each extra area and function a spell may hold. |
| `SPELL_MAX_COMPONENTS` | `4` | Most areas, and most functions, in one spell. |
| `SPELL_XP_BASE` / `SPELL_XP_GROWTH` | `100` / `1.15` | XP for the first level, and the factor for each one after. |
| `SPELL_XP_PER_MANA` | `1` | XP per point of mana a cast spends. |
| `SPELL_MAX_KNOWN` | `12` | Most spells a player knows at once. |
| `SPELL_INCANTATION_RANGE` | `32` | How far a vocal trigger carries; `-1` reaches everyone. |
| `SPELL_MAX_PARTICLES` / `SPELL_MAX_SOUNDS` | `3` / `2` | Most particles and sounds in a spell's `design` (0–6). |
| `UNSTABLE_CHALK` | `true` | Chalk lines rub out when the block under them goes. |
| `SPELL_POOL_START_<POOL>` / `SPELL_POOL_MAX_<POOL>` | `5` / `50` | Points a pool starts with, and holds at most. |

---

## Faith

Read by races with `creraces:faith` (see [[Races]]), e.g. `config:faith_daily_decay`.

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `FAITH_AGE_MULTIPLIER` | `0.1` | Extra prayer value per day of race age. |
| `FAITH_DAILY_DECAY` | `1` | Faith lost each sunrise the player is online. |
| `FAITH_DEATH_LOSS` | `0.1` | Share of faith lost on death. |
| `FAITH_SHRINE_RADIUS` | `32` | How far a donation box calls believers. |
| `FAITH_SHRINE_SPACING` | `64` | Least distance between one player's donation boxes. |
| `FAITH_BELIEVERS_PER_SHRINE` | `-1` | Most prayers one box takes a day. |
| `FAITH_PRAYER_DIME_CHANCE` | `0.1` | Chance a prayer leaves a dime instead of a penny. |
| `FAITH_CONVERSION_CHANCE` | `0.3` | Chance an Omamori converts a villager with no reputation. |
| `FAITH_CONVERSION_REPUTATION_FACTOR` | `0.01` | Added to that chance per point of reputation. |
| `FAITH_SPREAD_CHANCE` | `0.05` | Chance a praying believer converts its nearest neighbour. |
| `FAITH_SPREAD_MIN_CONDITIONS` | `0.75` | Living conditions a believer needs to convert others. |
| `FAITH_OPINION_FACTOR` | `0.005` | Share of a prayer gained or lost per point of opinion. |
| `FAITH_OPINION_RANGE` | `0.5` | How far opinion moves a prayer either way. |
| `FAITH_RENOUNCE_OPINION` | `-100` | Opinion at which a believer gives up its faith. |
| `FAITH_INHERIT_CHANCE` | `0.5` | Chance a baby with one believing parent believes. |
| `FAITH_CROWDING_LIMIT` | `2` | Neighbours within 2 blocks before conditions halve. |
| `FAITH_DEFAULT_CONDITIONS` | `0.5` | Conditions for believers without home or job memories. |
| `FAITH_DONATION_DEVOTION` | `0.5` | Prayers' worth of faith per coin of value donated. |
| `FAITH_DONATION_DAILY_LIMIT` | `3` | Coins one player can donate to one box a day. |
| `FAITH_VISITOR_PRAYER_DEVOTION` | `0.25` | Prayers' worth of a visitor's free daily prayer. |
| `FAITH_BLESSING_EFFECTS` | Speed, Haste, Strength, ... | Effects a blessing picks from. |
| `FAITH_BLESSING_PENNY_SECONDS` / `FAITH_BLESSING_DIME_SECONDS` | `240` / `600` | How long a blessing lasts, give or take a quarter. |
| `FAITH_BLESSING_DIME_AMPLIFIER` | `1` | Amplifier of a dime's blessing. |
| `FAITH_RANK_INACTIVE_DAYS` | `14` | Days unseen before a player drops out of `race:faith_rank`. |

---

## Entity Stats

| Entity | Keys (default) |
| :--- | :--- |
| Feather | `ENTITY_FEATHER_DAMAGE` (`2.0`), `ENTITY_FEATHER_GRAVITY` (`0.05`) |
| Poison Emitter | `ENTITY_POISON_EMITTER_HEALTH` (`16.0`), `_ARMOR` (`16.0`), `_FOLLOW_RANGE` (`16.0`), `_KNOCKBACK_RES` (`1.0`), `_MOBILE_MAX_HEALTH` (`16.0`), `_MOBILE_MOVEMENT_SPEED` (`0.35`), `_RADIUS` (`5.5`), `_LIFETIME_TICKS` (`2400`) |
| Tornado | `ENTITY_TORNADO_HEALTH` (`20.0`), `_ARMOR` (`5.0`), `_ATTACK_DAMAGE` (`3.0`), `_FLYING_SPEED` (`0.1`), `_MOVEMENT_SPEED` (`0.3`), `_LIFETIME_TICKS` (`2400`), `_RADIUS` (`2.5`), `_DIZZINESS_DURATION` (`60`), `_PULL_FORCE` (`0.05`), `_FOLLOW_RANGE` (`16.0`) |
| Troll Pillar | `ENTITY_TROLL_PILLAR_MAX_HEALTH` (`40.0`), `_ARMOR` (`10.0`), `_FOLLOW_RANGE` (`16.0`), `_KNOCKBACK_RES` (`1.0`), `_CURSE_RADIUS` (`5.0`), `_PULSE_INTERVAL` (`20`), `_CURSE_DURATION` (`100`), `_LIFETIME_TICKS` (`600`) |
| Remains | `REMAINS_HEALTH` (`10.0`), `REMAINS_DECAY_TIME` (`1200`) |

---

## Client

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `VISUAL_SYNC_DISTANCE` | `64` | Radius cosmetic addons are synced over. |
| `GSTATE_ENABLED` | `true` | Masculine and feminine appearances. |
| `RACE_ADDONS_ENABLED` | `true` | Cosmetic addons. |
| `RACE_OVERLAYS_ENABLED` | `true` | The race HUD. |
| `RACE_OVERLAY_OFFSET_X` / `_Y` | `0` | HUD offset in pixels. |
| `ENGINE_POPUPS_ENABLED` | `true` | Pop-up notifications such as level-ups. |
| `HUD_ANCHOR_X` / `_Y` | `-12` / `-9` | HUD anchor from the screen edge. |
| `HUD_PORTRAIT_X` / `_Y` | `14` / `13` | Portrait within the HUD. |
| `HUD_ABILITIES_X` / `_Y` | `54` / `17` | Ability slots within the HUD. |
| `HUD_BARS_X` / `_Y` | `16` / `62` | Resource bars within the HUD. |
| `BAR_LABEL_MODE` | `"name_value"` | Bar text: `name_value`, `name`, `value` or `none`. |
| `BAR_SHOW_SECONDS` | `true` | Cooldown bars show seconds left. |
| `HUD_BARS_GROW_UP` | `false` | Extra bars stack upward. |
| `HUD_ABILITIES_VERTICAL` | `false` | Ability slots in a column. |
| `HUD_SLOT_LABEL_SIDE` | `"below"` | Key label side: `below`, `above`, `left`, `right`. |
| `HUD_SCALE` | `1.0` | HUD scale. |

The HUD Editor in game writes the HUD values back to the config.

### Remote Documentation

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `WIKI_BASE_URL` / `WIKI_API_BASE` | `"https://creraces.wiki.gg"` | Wiki and API base URLs. |
| `WIKI_PAGE_PATH` | `"wiki"` | URL path for pages. |
| `WIKI_ABILITY_NAMESPACE` | `"Ability"` | Prefix of ability pages. |
| `DOC_CACHE_DIR` / `DOC_CACHE_FILENAME` | `"creraces/cache"` / `"wiki_docs.json"` | Where fetched docs are cached. |
| `DOC_FETCH_TIMEOUT_SECONDS` | `10` | Fetch timeout. |
| `DISABLE_REMOTE_DOCS` | `false` | Turns remote documentation off. |

---

## Developer

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `DEVELOPER_RESOURCE_PATH` | `""` | A `data` folder on disk (e.g. a source tree's `src/main/resources/data`) whose engine JSON (races, abilities, templates, globals, ...) replaces the packaged files namespace by namespace on each `/reload`. Recipes and tags aren't read from it. |
