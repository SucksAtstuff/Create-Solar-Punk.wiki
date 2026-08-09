# Kinetic Sprinkler

The Kinetic Sprinkler hydrates farmland and accelerates crop growth in an area beneath it. Pipe in **Water** for passive hydration and growth ticks, or **[[Fertilizer|Biochar]]** for forced instant growth every cycle.

## Crafting

| Recipe | Result |
|--------|--------|
| 4 Copper Ingot (top and middle corners) + 1 Andesite Alloy (middle center) + 1 Shaft (bottom center) | 1 Kinetic Sprinkler |

## Usage

Place the sprinkler with a shaft connected on top and fluid piped into any face. Every second it fires, it:

- Scans a **5×5 area** centered on itself (2-block radius)
- For each column, checks down to 5 blocks below the sprinkler for the first farmland or bonemealable block
- **Farmland**: sets its moisture to maximum
- **Bonemealable blocks** (crops, saplings, etc.): with plain Water, ticks them randomly like natural crop growth; with **Fertilizer** loaded, forces an immediate growth stage every cycle
- Consumes 100 mB of whichever fluid it holds per cycle

| Stat | Value |
|------|-------|
| Range | 5×5 (2-block radius) |
| Scan depth | 5 blocks below the sprinkler |
| Fluid tank | 4,000 mB |
| Fluid consumption | 100 mB per cycle (1 cycle/second) |

![Kinetic Sprinkler running on water](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/sprinkler_water.png)

## Fertilizer Mode

Loading **[[Fertilizer|Biochar]]** instead of Water switches the sprinkler to forced-growth mode: every valid crop in range advances a growth stage every cycle, instead of just getting a random growth chance. This is much faster than plain water but consumes Fertilizer, which has to be made from [[Biochar]].

![Kinetic Sprinkler running on Fertilizer](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/sprinkler_fertiziler.png)
