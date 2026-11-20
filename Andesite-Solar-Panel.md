# Andesite Solar Panel

The Andesite Solar Panel turns sunlight into **rotational force (SU)**. It's cheap and needs nothing but a view of the sky, which makes it the easiest way to start powering a Create factory.

## Crafting

![Andesite Solar Panel recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/andesite_solar_panel.png)

## Output

| Time | Speed | Stress capacity |
|------|-------|-----------------|
| Morning and evening | 8 RPM | 1,024 SU |
| Noon, clear | 16 RPM | 4,096 SU |
| Noon, raining or thundering | 8 RPM | 1,024 SU |
| Night | 0 | 0 |

- **Morning** is the first 2,000 ticks after sunrise, **noon** runs until tick 10,000, and **evening** lasts until sunset at tick 12,000.
- The panel needs an **open sky** above it. Anything that blocks the sky stops it.
- With [[Serene Seasons|Compatibility]], output goes up in summer and down in winter.
- In space with [[Create: Cosmonautics|Compatibility]], the panel follows the real sun.

## Agrivoltaics

Raise the panel over your crops and the plants cool it, so it gives **10% more stress capacity (SU)**. Its speed stays the same. It looks straight down through air for up to **4 blocks**, and the first block it hits has to be a plant: a crop, flower, sapling and so on. Ground blocks like Grass, Moss and Nylium don't count. Light passes through the panel, so the crops underneath still grow at normal speed.

Goggles show "Cooled by plants below" while the bonus is on. Configure it under `generators.agrivoltaics` (`bonus` and `range`).

## Rotation Direction

The shaft comes out of the bottom. Scroll on one of the panel's sides to switch between clockwise and counter-clockwise.

## Tips

- Pair it with a [[Kinetic Battery]] to keep machines running at night.
- Several panels on one shaft line add their stress capacity together.
- A Comparator reads 0 while it isn't generating, otherwise 1-15 by how directly it faces the sun. The **Sun Exposure** [[Display Link|Display Links]] shows the same as a %.
