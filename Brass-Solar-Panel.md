# Brass Solar Panel

The Brass Solar Panel turns sunlight into **Forge Energy (FE)** for mods that use it, and for the mod's own [[Streetlamp|Lights]] and [[Grow Lamp]]. For smaller amounts built into windows and roofs, see [[Solar Glass and Shingles]]. It doesn't make rotational force; for that, use the [[Andesite Solar Panel]].

## Crafting

Made in a **Mechanical Crafter**:

![Brass Solar Panel recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/brass_solar_panel.png)

### Photovoltaic Cell

Made by **sequenced assembly**, starting from a Glass Pane:

1. Deploy Polished Rose Quartz
2. Deploy a Copper Sheet
3. Press

![Photovoltaic Cell sequenced assembly](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/photovoltaic_cell.png)

## Output

| Time | FE per tick |
|------|-------------|
| Morning and evening | 40 FE/t |
| Noon, clear | 80 FE/t |
| Noon, raining or thundering | 40 FE/t |
| Night | 0 |

- Needs an **open sky** above it.
- Stores up to **100,000 FE** inside.
- Pushes power into any touching block that accepts FE, up to 80 FE/t per side. Cables and machines can also pull from it.
- Put a [[Wire Connector|Wires]] on it to send its power somewhere else over wires.
- Follows the seasons with Serene Seasons and the real sun in space, the same as the Andesite panel (see [[Compatibility]]).

The panel hums softly while it's generating.

## Agrivoltaics

Raise the panel over your crops and the plants cool it, so it makes **10% more FE**. It looks straight down through air for up to **4 blocks**, and the first block it hits has to be a plant: a crop, flower, sapling and so on. Ground blocks like Grass, Moss and Nylium don't count. Light passes through the panel, so the crops underneath still grow at normal speed.

Goggles show "Cooled by plants below" while the bonus is on. Configure it under `generators.agrivoltaics` (`bonus` and `range`).

## Comparators and Display Links

A Comparator reads 0 while it isn't generating, otherwise 1-15 by how directly it faces the sun. As a [[Display Link|Display Links]] source it shows **Sun Exposure**, **Sun Angle** and **Sun Offset**.
