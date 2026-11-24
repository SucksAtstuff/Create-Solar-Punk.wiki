# Solar Heater

The Solar Heater focuses sunlight to **melt items into fluids** and to **evaporate Water into Salt**. It's the first machine of the solar heat chain.

## Crafting

![Solar Heater recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/solar_heater.png)

## When It Works

- It needs an **open sky** above it.
- It only works during the **day**.
- **Rain** halves its speed.
- **Thunderstorms** stop it.

## Melting

Put an item in its input slot, by right-clicking it in or with a hopper or funnel. Each item takes **10 seconds** of sunlight.

| Input | Output |
|-------|--------|
| 1 Salt | 100 mB Molten Salt |
| 1 Salt Block | 1,000 mB Molten Salt |
| 1 Stone (any kind: Stone, Andesite, Diorite, Granite, Deepslate, Tuff and more) | 1,000 mB Lava |
| 1 Cobblestone (any kind) | 1,000 mB Lava |

The output tank holds **8,000 mB** of one fluid at a time. It won't melt an item into a different fluid than the one already in the tank, so empty it before switching from Salt to Stone.

Modpacks and datapacks can add their own melting recipes (`solarpunk:solar_heating`, see [[Custom Recipes]]).

## Evaporation

Pipe **Water** in, and the heater turns every **250 mB of Water into 1 Salt** every 10 seconds. Salt collects in the output slot (up to 64). Take it out by hand, or with a hopper or funnel.

![Water evaporating into Salt in the Solar Heater](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/salt_solarheater.png)

Melting and evaporation run at the same time, so one heater can do both.

Modpacks and datapacks can add their own evaporation recipes, any fluid into any item (`solarpunk:evaporating`, see [[Custom Recipes]]).

## Pipes

| Side | What it does |
|------|--------------|
| Top | Nothing. Pipes can't connect here, so they can't block the sky. |
| Sides and bottom | Water goes in, the melted fluid comes out |

Hoppers and funnels can only take Salt out of the output slot. They can't pull items back out of the input slot.

## Next Steps

- Pipe Molten Salt into a [[Heat Battery]].
- When you need more Molten Salt than a few heaters can make, build a [[Solar Power Tower]].
