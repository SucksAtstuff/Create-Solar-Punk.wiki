# Solar Plant Bed

The Solar Plant Bed is a raised bed for **one plant**, made for roofs and balconies. Its soil never dries out, so it needs no water nearby. A little solar panel on posts above it charges during the day, and at night it runs a grow light that makes the plant grow faster. It needs no cables: everything it uses, it makes itself.

## Crafting

![Solar Plant Bed recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/solar_plant_bed.png)

The Photovoltaic Cell is the same one used for the [[Brass Solar Panel]].

## Planting

Plant anything that grows on dirt or farmland on top: crops, melon and pumpkin stems, flowers, saplings and berry bushes. The soil counts as **watered farmland**, so crops grow at full speed with no water around.

## Power

| Stat | Value |
|------|-------|
| Panel, morning and evening | 2 FE/t |
| Panel, noon (clear) | 4 FE/t |
| Grow light use | 2 FE/t |
| Storage | 24,000 FE |

The panel needs an **open sky** above it. A full day of sun is enough to run the light through the whole night.

## What It Does

At night, while it has charge, the grow light switches on:

- It gives off **light level 13**.
- The plant on the bed grows **twice as fast**.

A **redstone signal** keeps the light off. Goggles show what the panel is making, what the light uses and how much is stored.

## Config

Under `machines.solar_plant_bed`: `morning_fe_per_tick`, `noon_fe_per_tick`, `fe_per_tick`, `buffer_capacity` and `growth_boost`.
