# Heat Battery

The Heat Battery converts [[Salt|Salt]] into stored thermal energy and releases it to adjacent Create boilers.

## Charging

Pipe **Molten Salt** into the Heat Battery (8000 mB tank capacity). Each tick it consumes 1 mB and converts it to heat, while passively losing a small amount of heat over time.

| Stat | Value |
|------|-------|
| Tank capacity | 8000 mB |
| Heat per mB | 10 |
| Heat decay | 2 per tick |
| Net gain while charging | +8 heat/tick |
| Maximum heat stored | 80,000 |

## Heat States

The top texture and emitted light level change with stored heat. **Superheated** kicks in once stored heat reaches 25% of the maximum (20,000 by default):

| State | Heat Stored | Boiler Output | Light Level |
|-------|-------------|---------------|-------------|
| Off | 0 | None | 0 |
| Heated | 1 – 19,999 | Heated | 4 |
| Superheated | 20,000+ | Superheated | 8 |

A comparator on the Heat Battery outputs a signal proportional to stored heat.

Place the Heat Battery directly adjacent to a Create boiler: it registers automatically as a heat source.

## Reaching Superheated

| Input source | Molten Salt rate | Can reach superheated? |
|---|---|---|
| 1 Solar Heater (salt items) | 0.5 mB/tick | Yes, slowly |
| 1 Solar Heater (salt blocks) | 5 mB/tick | Yes, quickly |
| Multiple heaters in parallel | scales | Faster |

Because heat decays at only 2/tick, even a slow input of molten salt will accumulate heat over time as long as the tank is not empty.
