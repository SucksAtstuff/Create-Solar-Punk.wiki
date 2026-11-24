# Fermentation Vat

The Fermentation Vat is a multiblock tank that ferments [[Biomass]] and Water into **Biofuel**, the fuel for the [[Biofuel Engine]].

## Crafting

![Fermentation Vat recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/fermentation_vat.png)

## Building It

Vat blocks join up like Create's Fluid Tanks: place them in a square and stack them up, to a maximum of **3×3 wide and 16 tall**. Placing a vat block onto an existing vat fills in the whole layer at once if you have enough blocks.

**Minimum working size:** a **2×2 footprint, at least 4 blocks tall**. Smaller vats can be built but won't ferment. Goggles tell you when it's too small.

## How It Works

Pipe in **Water** and insert **Biomass** or **Biomass Pellets** (hopper, funnel or by hand). Pipe **Biofuel** out of any side.

![Biomass and Water into Biofuel](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/biofuel.png)

Each batch takes **20 seconds** and uses **1 Biomass per block of footprint** (4 for a 2×2, 9 for a 3×3). The Water used and Biofuel made per batch depend on both width and height:

```
Biofuel per batch = 1,000 mB × width² × (height / 16)^1.5
```

The same amount of Water goes in as Biofuel comes out.

| Vat | Biomass per batch | Biofuel per batch | Biofuel per second | Biofuel Engines it can run |
|-----|-------------------|-------------------|--------------------|----------------------------|
| 2×2, 4 tall | 4 | 500 mB | 25 mB | 1 |
| 2×2, 16 tall | 4 | 4,000 mB | 200 mB | 8 |
| 3×3, 8 tall | 9 | 3,181 mB | 159 mB | 6 |
| 3×3, 16 tall | 9 | **9,000 mB** | **450 mB** | 18 |

Tall vats are far better than short ones, and they don't cost any extra Biomass.

Each vat block holds **8,000 mB** of Water and 8,000 mB of Biofuel.

## Rich Fertilizer

Put mob and farm waste in the vat instead of Biomass, and it brews **Rich Fertilizer** for the [[Kinetic Sprinkler]]:

- Rotten Flesh
- Spider Eye
- Poisonous Potato
- Bone
- Pufferfish

It works the same way as Biofuel, with Water.

**Oxygen**: composting needs air, so pipe **Oxygen** into any side and Rich Fertilizer batches run **twice as fast** (10 seconds). It uses 2 mB of Oxygen a second per block of footprint (8 for a 2×2, 18 for a 3×3). Biofuel is made without air, so the vat only takes Oxygen while it holds waste. Get Oxygen from a [[Bioreactor]], which Rich Fertilizer then speeds up in turn, or an [[Electrolyzer]]. The Oxygen tank holds 8,000 mB.

The vat holds one fluid at a time, so empty out the Biofuel before switching to Rich Fertilizer (or the other way around). Datapacks can add items with the `#solarpunk:fermentation_waste` tag, or add their own fermenting recipes (see [[Custom Recipes]]).

![Waste and Water into Rich Fertilizer](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/rich_fertilizer.png)

## Info

- Gauges on the sides show the water level.
- Goggles show the batch size, progress and tanks.
- It makes a sound while it's fermenting.
