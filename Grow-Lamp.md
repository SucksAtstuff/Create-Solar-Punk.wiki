# Grow Lamp

The Grow Lamp is a purple grow light that runs on **Forge Energy (FE)**. While it's on, crops below it grow faster, and they keep growing at night and underground.

![Grow Lamps, hanging from a ceiling and from a wall](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/grow_lights.png)

## Crafting

Makes 2:

![Grow Lamp recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/grow_lamp.png)

[[Copper Wire|Wires]] is cut from Copper Sheets with a Mechanical Saw.

## Placing It

The lamp hangs from:

- a **ceiling** (a full block face above it), or
- a **wall** (a full block face) at either end of the tube, or
- **another Grow Lamp** running the same way, so you can hang a row of them off one wall.

Small blocks like [[Wire Connectors|Wires]] don't count as a ceiling or wall.

Without a ceiling, it shows a mounting rail on top. Click a wall to run the tube away from it; under a ceiling, it runs the way you're looking. It breaks if it loses everything holding it up.

## Power

| Stat | Value |
|------|-------|
| Power use while on | 8 FE/t |
| Storage | 10,000 FE |
| Max input | 200 FE/t |

It takes FE on **any side**, from cables or a [[Wire Connector|Wires]]. It's on whenever it has power, and a **redstone signal** switches it off.

## What It Does

While it's on:

- It gives off **light level 15**, so crops grow at night and in caves.
- Plants in the **3×3 area below it**, up to **6 blocks down**, grow **twice as fast**. In each column it boosts the first plant it finds, and a solid block stops it.

It stacks with the [[Greenhouse]] boost, the [[Kinetic Sprinkler]] and other Grow Lamps.

Hung beside or above a [[Bioreactor]], it stands in for the sun and keeps the algae growing at night.

Goggles show its power use, how much it has stored and how many plants it's reaching.

## Config

Under `machines.grow_lamp`: `fe_per_tick`, `buffer_capacity`, `max_receive`, `range` and `growth_boost`.
