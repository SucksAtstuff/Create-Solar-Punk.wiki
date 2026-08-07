# Firebox Boiler

The Firebox Boiler is a cheap, early-game source of **Steam**. Unlike the [[Solar Power Tower]], it needs no Salt, no sunlight, and no multiblock - just fuel and water.

## Crafting

| Recipe | Result |
|--------|--------|
| 7 Iron Ingot (frame) + 1 Furnace (middle row, center) + 1 Bucket (bottom row, center) | 1 Firebox Boiler |

## Usage

Feed it any item that works as furnace fuel - coal, charcoal, logs, planks, lava buckets, Biochar, and so on. Pipe water into any face. While lit, it converts water into Steam at a fixed rate, drawing from the fuel item's normal burn time.

The boiler only lights a new piece of fuel once it actually has water to boil and room in its Steam tank - it won't waste fuel sitting idle.

| Stat | Value |
|------|-------|
| Steam output | 2 mB/tick while lit |
| Water consumption | 2 mB/tick while lit (1:1 with Steam) |
| Water tank | 4,000 mB |
| Steam tank | 4,000 mB |

## Fluid I/O

Water fills in through any face; Steam drains from any face. There is no blocked face like the Solar Heater - the boiler doesn't need sky access.

## Role

The boiler is deliberately weak per block - a maxed-out Solar Power Tower in Steam mode produces 21 mB/t, far more than a single Firebox Boiler's 2 mB/t. It's meant to bootstrap a [[Steam Turbine]] early, before you've built up to a full Solar Power Tower, not to replace the tower at scale. A wall of several boilers with a steady fuel supply can still get a turbine spinning.