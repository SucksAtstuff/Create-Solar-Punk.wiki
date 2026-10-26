# Create: Solarpunk

A NeoForge mod for Minecraft 1.21.1 that adds renewable power to the Create ecosystem: solar panels, solar heat and thermal storage, steam turbines, biofuel, geothermal power, nuclear fusion, a Particle Accelerator, and an optional global warming system.

This wiki is written for **version 2.0**. If you're watching an older video or guide, some recipes will be different - JEI always shows the current ones, and every machine has a Ponder scene (hold **W** while hovering over it).

## Requirements

- Minecraft 1.21.1
- NeoForge 21.1.228+
- Create 6.0.10+
- GeckoLib 4.7.2+

Optional mods that add features are listed on the [[Compatibility]] page.

## How Everything Fits Together

There are several independent ways to make power. You don't need all of them - pick whichever suits your base, and grow into the bigger ones.

**Solar panels** - the simplest option.
- [[Andesite Solar Panel]] makes rotational force (SU) by day
- [[Kinetic Battery]] stores SU to cover the night
- [[Brass Solar Panel]] makes Forge Energy (FE) for mods that use it

**Solar heat** - sunlight melts Salt, and the hot salt runs Create's boilers.
1. Find or make [[Salt]]
2. Melt it into Molten Salt in a [[Solar Heater]]
3. Pipe Molten Salt into a [[Heat Battery]] under a Create Fluid Tank boiler
4. Scale up with a [[Solar Power Tower]] and a field of [[Solar Mirror]]s
5. Turn spare Molten Salt back into Salt with a [[Crystallizer]]

**Steam** - a big turbine that outputs a lot of SU.
1. Make Steam in a [[Firebox Boiler]] (early), a [[Solar Power Tower]] in Steam mode, or a [[Fusion Reactor]]
2. Burn it in a [[Steam Turbine]]

**Biofuel** - power that doesn't care about the sun.
1. Crush or mill plants into [[Biomass]]
2. Burn it in a [[Biomass Gasifier]], or ferment it into Biofuel in a [[Fermentation Vat]] and burn that in a [[Biofuel Engine]]
3. Use the [[Biochar]] the Gasifier leaves behind to make Fertilizer for a [[Kinetic Sprinkler]]

**Geothermal** - free power if you find a vent.
- Put a [[Geyser Cap]] on a Geyser Vent

**Endgame**
- [[Lithium and Beryllium]] - the metals for fusion
- [[Fusion Reactor]] - turns Deuterium and Lithium into huge amounts of Steam
- [[Particle Accelerator]] - smashes items together into rarer materials, including Tritium for the reactor

**Optional**
- [[Global Warming]] - a pollution system that's off by default. Fuel-burning machines slowly kill the land around them, and the [[Biofilter]] cleans it up

## Guides

- [[Progression Guide]] - a suggested path from your first Salt to a Fusion Reactor
- [[Achievements]] - the mod's advancement tab
- [[Display Links]] - which machines can show their stats on Create displays
- [[Compatibility]] - optional mods and what they add

## A Note on Stress Units

Create measures a generator's stress capacity "per RPM". This wiki always gives the **total SU** you'll see in your network (capacity × speed), along with the speed. For example, an Andesite Solar Panel at noon gives 4,096 SU at 16 RPM.

## Links

- [Report a bug or suggest something](https://github.com/SucksAtstuff/Create-Solar-Punk/issues)
- [Progress board](https://app.milanote.com/1WkoDV1EO0yY5F?p=lX3oRKKq2ax) - what's being worked on between releases
