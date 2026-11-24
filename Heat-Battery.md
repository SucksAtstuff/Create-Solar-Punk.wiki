# Heat Battery

The Heat Battery turns **Molten Salt** into stored heat and uses it to heat a **Create boiler**, the same way a Blaze Burner does. Unlike a Blaze Burner, it keeps the boiler going for a long while after the salt runs out.

## Crafting

![Heat Battery recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/heat_battery.png)

## Setup

1. Place the Heat Battery **under** a Fluid Tank, where you'd normally put a Blaze Burner.
2. Pipe **Molten Salt** into it.

## How It Works

While it has Molten Salt, the battery uses **1 mB per tick** and gains heat. It also loses a little heat every tick, whether or not a boiler is attached.

| Stat | Value |
|------|-------|
| Molten Salt tank | 8,000 mB |
| Molten Salt use | 1 mB per tick (20 mB per second) while it has any |
| Heat per mB | 10 |
| Heat loss | 2 per tick |
| Max heat | 80,000 |

### Heat Levels

| Level | Stored heat | Boiler gets |
|-------|-------------|-------------|
| Off | 0 | Nothing |
| Heated | 1 to 19,999 | Heated |
| Superheated | 20,000+ (a quarter full) | Superheated |

The top of the block glows brighter as it heats up.

### How Long It Lasts

- A full tank of Molten Salt lasts almost **7 minutes**.
- Once the salt is gone, a fully charged battery stays **Superheated for about 25 minutes**, then Heated for about 8 more.

So a battery doesn't need a nonstop supply. A [[Solar Power Tower]] can fill it by day and the stored heat covers the night.

## Feeding a Full Boiler

A max-size Create boiler needs 9 Heat Batteries. That's 9 mB of Molten Salt per tick around the clock. A max-size [[Solar Power Tower]] makes 18 mB per tick during the day, which averages out to exactly that.

![A level 18 steam engine boiler heated by Heat Batteries](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/level_18_steam_engine_with_heat_batteries.png)

*A level 18 (max-size) boiler running on Heat Batteries, with Molten Salt piped in.*

## Info

- Goggles show the stored heat and heat level.
- A comparator reads how much heat is stored.
- It works as a [[Display Link|Display Links]] source (charge % and heat level).
- Modpacks can let it store heat from other fluids (see [[Custom Recipes]]).

## Create: New Age

With Create: New Age installed, the Heat Battery also connects to New Age's heat pipes and machines. Its temperature follows its charge: a full battery heats them, an emptier one soaks up their heat. See [[Compatibility]].
