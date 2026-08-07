# Global Warming

The global warming system is **disabled by default**. Enable it in the config under `[global_warming]`.

When active, machines that burn fuel or generate heat emit black smoke and accumulate **pollution** in the chunks around them. Let it build up long enough and the land starts to die - grass withers, dirt crumbles to ash, plants vanish, and the biome itself converts to a dead wasteland. Cleaning up the pollution reverses the damage over time.

The system is designed to make renewable energy the only sustainable long-term choice.

---

## Pollution Sources

### Explicit Sources

These blocks are always tracked, with a per-block pollution rate configurable in `per_block_pollution`:

| Block | Default rate (per second) |
|-------|--------------------------|
| Campfire | 2 |
| Soul Campfire | 3 |
| Furnace | 5 |
| Smoker | 4 |
| Blast Furnace | 8 |
| Blaze Burner *(Create)* | 15 |
| Steam Engine *(Create)* | 20 |
| [[Biomass Gasifier]] | 5 |
| [[Biofuel Engine]] | 10 |
| [[Firebox Boiler]] | 6 |
| Diesel Engine *(Create: Diesel Generators)* | 15 |
| Large Diesel Engine *(Create: Diesel Generators)* | 30 |
| Huge Diesel Engine *(Create: Diesel Generators)* | 50 |

Diesel engine entries only take effect if Create: Diesel Generators is installed; they have no effect otherwise.

### Create Aeronautics

All 16 dye-colour variants of the **Portable Engine** are tracked when Create Aeronautics is installed. Their rate is controlled by a single config entry (`aeronautics_portable_engine_pollution_per_second`, default **15**) that applies to all colours. Engines on an airship correctly accumulate pollution in the real-world chunk beneath the airship, even though they run in a simulated sublevel.

### Blacklist

Block IDs in `pollution_blacklist` never count as pollution sources, even if they're in the explicit list above or matched by an auto-detect keyword. By default this excludes **Create: New Age's Generator Coil** (`create_new_age:generator_coil`), which would otherwise be caught by the `generator` auto-detect keyword despite not actually burning anything.

### Auto-Detection

Any block from any mod whose registry name contains a combustion-related keyword is automatically treated as a pollution source, even with no explicit compatibility. This covers most engines, furnaces, and similar machines from mods not listed above.

Default keywords: `furnace`, `engine`, `motor`, `boiler`, `burner`, `kiln`, `forge`, `oven`, `incinerator`, `smokestack`, `generator`

Auto-detected blocks emit a low fallback rate (default **3 per second**) and only count if they have internal state (a block entity) - purely decorative blocks with matching names are ignored.

Blocks already in the explicit sources list above are never double-counted.

---

## Effects

Pollution spreads outward from each active source in a configurable radius (default 64 blocks). Each affected chunk accumulates a running total.

Once a chunk crosses the **decay threshold** (default 10,000 units), it begins to degrade on a regular interval:

- Grass block - Dead Grass - Ruined Dirt - Ash Block
- Leaves drop away
- Flowers wither to dead bushes
- Grasses and ferns disappear

When the chunk is pushed far enough past the threshold, its **biome converts** to a dead wasteland (default: Badlands).

Trees slow the spread - each leaf block in a chunk absorbs a small amount of pollution per interval before dying off.

---

## Cleanup

Pollution decays naturally over time (default 1 unit per second per chunk). To speed recovery:

- **Plant trees** - leaves absorb pollution passively each interval
- **Build a [[Biofilter]]** - actively removes pollution from a configurable radius while powered

Once a chunk drops back below the threshold, block healing begins and the biome restores to its original state.

---

## Config Reference

All settings are under `[global_warming]` in `solarpunk-common.toml`.

| Key | Default | Description |
|-----|---------|-------------|
| `enabled` | `false` | Master toggle |
| `pollution_per_active_source_per_second` | `5` | Fallback rate for tagged blocks with no explicit entry |
| `per_block_pollution` | *(see above)* | Per-block overrides in `block_id=amount` format |
| `aeronautics_portable_engine_pollution_per_second` | `15` | Rate for all Aeronautics portable engines |
| `auto_detect_keywords` | *(see above)* | Keywords matched against block registry paths |
| `auto_detect_pollution_per_second` | `3` | Rate for auto-detected blocks |
| `pollution_blacklist` | `create_new_age:generator_coil` | Block IDs that never count as pollution sources |
| `pollution_radius_blocks` | `64` | Spread radius from each source |
| `pollution_decay_rate_per_second` | `1` | Passive decay per chunk per second |
| `leaf_absorption_per_interval` | `1` | Pollution absorbed per leaf block per decay interval |
| `biofilter_absorption_per_second` | `10` | Pollution removed per second by each Biofilter |
| `biofilter_radius_blocks` | `32` | Biofilter effective radius |
| `biome_decay_threshold` | `10000` | Pollution level that triggers biome conversion |
| `biome_decay_interval_ticks` | `1200` | Ticks between decay/conversion checks (1200 = 1 minute) |
| `blocks_decayed_per_interval` | `8` | Surface blocks replaced per polluted chunk per interval |
| `dead_biome` | `minecraft:badlands` | Biome polluted chunks convert to |