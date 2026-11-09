# Solar Glass and Shingles

Building blocks with solar cells built in. They make a little **Forge Energy (FE)** under open sky, so your windows and roof can be the solar array.

![Solar Glass, Solar Glass Pane, Solar Shingles and Solar Glass Shingles](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/solar_glass_and_shingles.png)

## Crafting

| Block | Recipe |
|-------|--------|
| Solar Glass | 8 Glass around a Photovoltaic Cell, makes 8 |
| Solar Glass Pane | 6 Solar Glass in two rows, makes 16 |
| Solar Shingles | Solar Glass Panes over Andesite Alloy, laid like stairs, makes 6 |
| Solar Glass Shingles | Solar Glass laid like stairs, makes 6 |

![Solar Glass recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/solar_glass.png) ![Solar Shingles recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/solar_shingles.png) ![Solar Glass Shingles recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/solar_glass_shingles.png)

The Photovoltaic Cell recipe is on the [[Brass Solar Panel]] page.

## Output

| Block | Dawn and dusk | Noon |
|-------|---------------|------|
| Solar Glass | 2 FE/t | 4 FE/t |
| Solar Glass Pane | 1 FE/t | 2 FE/t |
| Solar Shingles / Solar Glass Shingles | 4 FE/t | 8 FE/t |

- They need **open sky** above them, so glass works as a skylight or a window with nothing over it.
- With [[Create: Aeronautics|Compatibility]] installed, **shingles** make up to 1.5x more on a roof sloping toward the sun, and a slope facing away still gets a quarter of a flat roof's output from the rest of the sky. Without it, every slope makes the same. Glass always makes the same whichever way it faces.
- Rain and the seasons affect them like other solar blocks.

## Shingle Roofs

Solar Shingles are stepped roofing that bends into corners like stairs. A roof alternates half-height and full-height pieces, going up one block every two. Inner and outer corners join shingles of the same kind.

## Sharing Power

Each block stores what it makes (2,000 FE per glass block, 4,000 FE per shingle). Touching Solar Glass and Shingles **share their power** with each other, so you can take a whole roof's output from **any one block** with a cable or a [[Wire Connector|Wires]]. They also push power into touching machines.

## In a Greenhouse

Solar Glass, Panes and Solar Glass Shingles count as greenhouse glass, so a [[Greenhouse]] with a solar roof grows crops and makes power at the same time.

## Config

Under `generators.solar_glass` and `generators.solar_shingles`. Set `generators.sun_angle` to `false` to turn off the effect of slopes and contraption tilt.
