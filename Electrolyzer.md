# Electrolyzer

The Electrolyzer splits **Water** into **Hydrogen** and **Oxygen** with **Forge Energy (FE)**. Store your daytime solar power as gas, and burn it back into FE at night in a [[Fuel Cell]] stack.

![An Electrolyzer with Water in its tubes](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/electrolyzer.png)

## Crafting

![Electrolyzer recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/electrolyzer.png)

## Using It

It's a glass voltameter with a copper flange on each side.

It faces you when you place it.

- **FE** goes in from any face.
- **Hydrogen** comes out of the flange on the **left** as you look at its front.
- **Oxygen** comes out of the flange on the **right**.
- **Water** goes in through any other face.

Pump each gas out of its own flange, so the pipes never mix. A bucket on it takes Water in, or takes out Hydrogen first, then Oxygen.

You can watch it work: Water sits in the top bulb, and the gas collects at the top of each tube, pushing the Water down as it fills.

## Numbers

| Uses | Makes |
|------|-------|
| 40 FE/t and 2 mB of Water per tick | 2 mB of Hydrogen and 1 mB of Oxygen per tick |

That's twice as much Hydrogen as Oxygen, as in real water. It stops when **either** gas tank is full, so pipe both out.

Each tank holds 4,000 mB, and it stores 10,000 FE (taking up to 400 FE/t).

## What the Gases Are For

- **Hydrogen** and **Oxygen** together go into a [[Fuel Cell]] stack, which turns them back into FE and Water. One Electrolyzer feeds two Fuel Cells.
- The [[Bioreactor]] also makes Oxygen, so algae can supply the Oxygen side of a fuel cell.
- Oxygen also boosts a [[Biomass Gasifier]] or [[Biofuel Engine]] by 50%.
- With Create: Northstar Redux, the Electrolyzer can make Northstar's **Liquid Hydrogen** instead, for its rockets or the [[Steam Turbine]] (see [[Compatibility]]).

## Config

Under `machines.electrolyzer`: `fe_per_tick`, `water_per_tick`, `buffer_capacity`, `max_receive` and `northstar_hydrogen`. Tank size is `electrolyzer_mb` under `tanks`.
