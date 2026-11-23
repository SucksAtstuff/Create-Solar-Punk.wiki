# Crystallizer

The Crystallizer cools **Molten Salt** with **Water** and turns it back into **Salt**, with a little **Steam** left over. It's a much faster source of Salt than evaporating Water in a [[Solar Heater]], and it works day and night.

![Crystallizer making Salt](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/crystallizer_in_use_salt.png)

## Crafting

![Crystallizer recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/crystallizer.png)

## Recipe

| Fluid in | Fluid in | Result | Leftover | Time |
|----------|----------|--------|----------|------|
| 100 mB Molten Salt | 50 mB Water | 4 Salt | 25 mB Steam | 5 seconds |

![Crystallizer recipe in JEI](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/salt_crystallizer.png)

## Using It

- Pipe **both fluids into any side**. It sorts them into the right tanks by itself.
- Salt goes to the output slot. Take it by hand, or with a hopper or funnel.
- Pipe the **Steam** out of any side, or it fills up and the machine stops. A [[Steam Turbine]] can use it.

| Tank | Size |
|------|------|
| First fluid in | 4,000 mB |
| Second fluid in | 4,000 mB |
| Leftover fluid out | 4,000 mB |

It hisses each time it finishes a batch.

## Why Turn Molten Salt Back Into Salt?

Molten Salt from a [[Solar Power Tower]] gives you a lot of cheap Salt this way. You can use it for more [[Heat Battery]] blocks, or mix it into Lithium Dust for the [[Fusion Reactor]] (see [[Lithium and Beryllium]]).

## Custom Recipes

The Crystallizer uses its own recipe type (`solarpunk:crystallizing`): one or two fluids in, an item out, and an optional leftover fluid. Modpacks and datapacks can add their own recipes, and they show up in JEI. See [[Custom Recipes]] for KubeJS and datapack examples.
