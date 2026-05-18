# Solar Heater

The Solar Heater concentrates sunlight onto a mirrored surface to melt items into fluid and evaporate water into [[Salt]].

## Requirements

- Clear sky directly above the block
- Daytime (before 12000 ticks)
- No thunder
- Rain halves processing speed (skips every other tick)

> **Note:** Pipes must connect to the sides or bottom. The top face is intentionally blocked so pipes don't occlude the sky check.

## Placement

The Solar Heater is directional and faces the player when placed. Use a Create wrench on the **top face** to rotate it. Shift-wrench to pick it up instantly.

## Item Melting

Right-click a salt item or salt block into the input slot. The heater melts it over **200 ticks (10 seconds)** of direct sunlight. Output fluid collects in the internal tank (8000 mB capacity) and can be piped out from any non-top face.

| Input | Output | Time |
|-------|--------|------|
| 1 Salt | 100 mB Molten Salt | 200 ticks |
| 1 Salt Block | 1000 mB Molten Salt | 200 ticks |

## Water Evaporation

Pipe water into any non-top face. The heater evaporates 250 mB of water every 200 ticks, depositing 1 salt crystal into the output slot (holds up to 64). Extract salt with a hopper, funnel, or by shift-right-clicking the block.

## Fluid I/O

| Face | Fill | Drain |
|------|------|-------|
| Top | (none) | (none) |
| Sides / Bottom | Water | Molten Salt |

## Goggle Readout

Wearing Create engineer's goggles while looking at the heater shows:
- Item being melted and progress
- Water tank level and evaporation progress
- Output fluid type and amount
- Salt crystals in the output slot