# Biomass Gasifier

The Biomass Gasifier burns biomass to generate rotational force (SU).

## Usage

Place **Biomass** or **Biomass Pellets** into the input slot. The gasifier burns automatically and consumes the next item when the current one runs out. The slot holds up to 64 items.

Each burn cycle produces **[[Biochar]]** in the output slot. The gasifier pauses if the output slot is full, so keep it drained with a funnel or chute.

## Output

| Stat | Value |
|------|-------|
| Speed | 8 RPM |
| Stress capacity | 256 SU |

## Rotation Direction

Scroll on the side of the block, away from the shaft faces, to toggle the output between clockwise and counter-clockwise - the same control scheme as the [[Andesite Solar Panel]].

## Fuel

| Fuel | Burn time | Biochar produced |
|------|-----------|-----------------|
| Biomass | 200 ticks (10 seconds) | 1 |
| Biomass Pellet | 400 ticks (20 seconds) | 2 |

**Biomass Pellets** burn slower but yield double the Biochar, making them the better choice when farming Biochar for Fertilizer. Raw Biomass is faster to feed in and works fine for pure power generation.

All values are configurable.

## Biomass Pellets

Pellets are made by compacting **2 Biomass** in a Mechanical Press over a Basin. They cannot be crafted by hand.

To convert pellets back to raw Biomass, combine 4 pellets in a crafting grid.