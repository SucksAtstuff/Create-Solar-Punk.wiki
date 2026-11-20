# Greenhouse

The **Greenhouse Controller** turns a closed room with a glass roof into a greenhouse. Plants under the glass grow faster, bees inside speed them up even more, and with [[Global Warming]] on, a sealed greenhouse is safe from pollution. It needs no power.

## Crafting

![Greenhouse Controller recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/greenhouse_controller.png)

## Building a Greenhouse

1. Build a **closed room**. Walls and floor can be any solid block, glass or glass panes.
2. Give it a **roof of greenhouse glass** (see below) over the plants.
3. Place the Greenhouse Controller **in a wall, facing inside**.

Doors, trapdoors and fence gates count as wall while they're **closed**. Leave one open and the greenhouse isn't sealed anymore.

The controller checks the room every **5 seconds**. A greenhouse can hold up to **8,192** blocks of air; a bigger room, or one with a hole in it, doesn't count as sealed.

Goggles on the controller show whether it's sealed, how many plants it found and how much faster they grow. A Wrench turns it or picks it up, and it has a Ponder scene.

### Which Glass Counts

A plant gets the boost when the **first block straight above it** is one of these:

- Greenhouse Glass and Clear Greenhouse Glass, and their panes
- Greenhouse Panel and Large Greenhouse Panel
- [[Solar Glass|Solar Glass and Shingles]], Solar Glass Pane and Solar Glass Shingles

So a solar glass roof makes power and grows crops at the same time.

## What It Does

| | Growth speed |
|---|--------------|
| Sealed greenhouse | 2x |
| Sealed greenhouse with a Bee inside | 2.5x |

It works on crops, saplings, flowers, Sugar Cane, Cactus, Bamboo and other plants. It stacks with [[Grow Lamp]]s and the [[Kinetic Sprinkler]].

If several controllers face the same room, only one of them runs it.

### With Global Warming

- A sealed greenhouse is **safe from decay**: grass, dirt, leaves and plants inside don't die, even in a polluted chunk.
- When pollution turns the chunk into the dead biome, the inside keeps its **original biome**, so grass and leaves in there stay green.

### With Serene Seasons

Crops under greenhouse glass (and Solar Glass) grow in **every season**.

## Greenhouse Glass

![Greenhouse Glass, panes and panels](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/greenhouse_glass.png)

| Block | Recipe |
|-------|--------|
| Greenhouse Glass | 8 Glass around a Copper Ingot, makes 8 |
| Clear Greenhouse Glass | Greenhouse Glass in a Stonecutter (and back) |
| Glass panes | 6 of the glass in two rows, makes 16 |
| Greenhouse Panel | 8 Greenhouse Glass around any Sand, makes 8 |
| Large Greenhouse Panel | Greenhouse Panel in a Stonecutter (and back) |

![Greenhouse Glass recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/greenhouse_glass.png)

The panels are frosted: you can't see through them, but they still let light in.

## Display Links

The controller works with [[Display Links]]: **Greenhouse Status**, **Greenhouse Plant Count** and **Greenhouse Growth Speed**.

A Comparator on the controller reads 0 while it isn't sealed, otherwise stronger the faster plants grow (10 by default, 15 with bees inside).

## Config

Under `machines.greenhouse_controller`: `scan_interval_ticks`, `max_volume`, `growth_boost` and `pollination_bonus`.

Sealing your first greenhouse earns the "Glasshouse Gardener" advancement.
