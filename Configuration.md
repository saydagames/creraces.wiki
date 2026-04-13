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
- **Description**: Sets the maximum hardness of blocks that can be removed by the `creraces:remove_block` action.
- **Logic**:
    - If set to `-1.0`, all blocks (including Bedrock) can be removed.
    - If set to a positive value (e.g., `50.0`), any block with `hardness < 0` (indestructible) is protected, and only blocks with `0 <= hardness <= limit` can be removed.
- **Override**: Abilities can bypass this limit using the `"bypass": true` parameter in their JSON definition.

### `BREAK_BLOCKS_MAX_RADIUS`
- **Default**: `-1` (Unrestricted)
- **Description**: Caps the maximum radius allowed for the `creraces:break_blocks` action.

### `AOE_MAX_RADIUS`
- **Default**: `-1` (Unrestricted)
- **Description**: Caps the maximum radius for Area of Effect (`creraces:aoe`) actions.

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
- **Default**: `-1` (Unrestricted)
- **Description**: Caps the string length of NBT keys used in entity data modification.

### Scaling Integration
Configuration fields can be read dynamically by the engine using the `config:` prefix. See **[[Scaling Values#configuration-values-config]]** for usage details.

---

## Gameplay Tuning

### `ABILITY_HASTE_CAP`
- **Default**: `40.0`
- **Description**: The maximum percentage reduction for ability cooldowns. 40.0 = 40% reduction.
