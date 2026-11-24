# Biomass Gasifier

The Biomass Gasifier burns [[Biomass]] for **rotational force** and leaves [[Biochar]] behind. It's the quickest way to get power out of the biofuel chain.

## Crafting

![Biomass Gasifier recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/biomass_gasifier.png)

## Using It

Put **Biomass** or **Biomass Pellets** in its fuel slot (up to 64), by hand or with a hopper or funnel. It burns them one at a time and makes power while anything is burning. The shaft comes out of the bottom.

| Stat | Value |
|------|-------|
| Speed | 8 RPM |
| Stress capacity | 2,048 SU |

| Fuel | Burns for | Biochar left |
|------|-----------|--------------|
| Biomass | 10 seconds | 1 |
| Biomass Pellet | 20 seconds | 2 |

It also burns anything else tagged `c:bio_fuels`, like Biomass. Modpacks can add other fuels (see [[Custom Recipes]]).

## Oxygen Boost

Pipe **Oxygen** in as well and it burns hotter: **50% more stress capacity**, at the same speed. It uses 5 mB of Oxygen a second while running, and Goggles show an **Oxygen boost** line while it's on. Oxygen only boosts a fuel, so it does nothing without something burning.

Get Oxygen from an [[Electrolyzer]], or from a [[Bioreactor]], which would otherwise vent it. The Oxygen tank holds 2,000 mB and can't be pumped back out.

| | Without Oxygen | With Oxygen |
|------|-------|-------|
| Stress capacity | 2,048 SU | 3,072 SU |
| Oxygen use | none | 5 mB per second |

## Biochar

Every burnt item leaves [[Biochar]] in the output slot. **If the output slot is full, the Gasifier stops**, so take Biochar out with a hopper, funnel or chute. Automation can only take Biochar out; it can't pull out the fuel.

## Rotation Direction

Scroll on one of its sides to switch between clockwise and counter-clockwise.

## Pollution

With [[Global Warming]] turned on, a burning Gasifier pollutes the area around it.
