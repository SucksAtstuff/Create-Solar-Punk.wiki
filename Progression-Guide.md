# Progression Guide

## Early Game: First Heat

1. Explore **deserts, badlands, or savannas** and dig down to Y=48–90 to find [[Salt]] deposits
2. Mine salt blocks with any pickaxe
3. Craft a **[[Solar Heater]]** and place it somewhere with a completely clear sky above it
4. Right-click a salt item into the heater's input slot
5. Wait for daytime: the heater melts the salt into Molten Salt over 10 seconds
6. Use a bucket or pipe to collect the Molten Salt

## Mid Game: Boiler Integration

7. Craft a **[[Heat Battery]]** and pipe Molten Salt into it
8. Place the Heat Battery adjacent to a Create boiler: it acts as the heat source automatically
9. For electricity, place a **[[Brass Solar Panel]]** with full sky access and connect it to your FE network
10. Set up a water supply piped into the Solar Heater's side: it will auto-produce salt via evaporation (250 mB water every 10 seconds)
11. Once you have Molten Salt to spare, a **[[Crystallizer]]** turns it (plus a little water) straight back into Salt in bulk - much faster than waiting on evaporation

## Biofuel Chain

The biofuel chain is an alternative energy path that doesn't depend on sunlight.

1. Craft **Biomass** from organic matter (leaves, plants, etc.)
2. Load biomass into a **[[Biomass Gasifier]]** for a quick source of SU
3. For sustained output, feed biomass and water into a **[[Fermentation Vat]]**: it produces Biofuel per batch
4. Pipe the Biofuel into a **[[Biofuel Engine]]** to keep machines running through the night and during rain

Build the Fermentation Vat at least a 2×2 footprint and 4 blocks tall - anything smaller won't ferment. Widen it further to process more per batch; stack it taller to hold a bigger reserve.

Every fuel item burned in the Gasifier also drops **[[Biochar]]** in its output slot. Mix Biochar with water in a Create basin to make **Fertilizer**, then pipe it into a **[[Kinetic Sprinkler]]** for forced instant crop growth - a good side loop once your farms need to keep up with a growing biomass demand.

## Geothermal Power

Find a **Geyser Vent** spawning naturally in desert, badlands, or savanna biomes, then place a **[[Geyser Cap]]** on top. It generates rotational force continuously with no fuel or sunlight required - ideal as a base-load power source.

## Late Game: Solar Power Tower

The **[[Solar Power Tower]]** is the endgame molten salt generator. It produces far more output than multiple Solar Heaters and scales with how well you build around it.

1. Build a **3×3 footprint** of Solar Power Tower blocks stacked at least 3 blocks high (use the item while looking at an existing tower's side to auto-fill a column)
2. Ensure the **top block has clear sky access**
3. Pipe water into any face of the tower
4. Place **[[Solar Mirror|Solar Mirrors]]** on the ground around the tower, within its search radius - they link automatically as long as they have open sky and a clear line of sight to the tower
5. The tower converts water into Molten Salt during daytime only; rain and thunderstorms pause production

**Mirror sweet spot:** for a max-size 3×3×20 tower the optimal count is 128 mirrors, which is also the hard tracking limit - build toward that and you can't over-mirror at max size. Smaller towers have a smaller search radius and a lower optimal count; see [[Solar Power Tower]] for the exact numbers.

**Water demand:** a full 3×3 tower uses 9 mB of water per mB of salt produced - plan a dedicated water supply.

### Scaling Checklist

- Run **multiple Solar Heaters** in parallel for mid-game throughput while building the tower
- Use **[[Andesite Solar Panel]]** to supplement your kinetic network with free rotational power during the day
- Chain **[[Kinetic Battery]]** to buffer rotational energy through the night and during rain
- Build a tall **[[Fermentation Vat]]** to accumulate large biofuel reserves for overnight operation

## Endgame: Steam Turbine

The **[[Steam Turbine]]** converts Steam into rotational force at a scale nothing else in the mod matches. Get Steam flowing to it one of two ways:

- **Early bootstrap:** craft a **[[Firebox Boiler]]** (iron, a furnace, a bucket) and feed it any furnace fuel plus piped-in water - weak per block, but enough to get a small turbine running before you've built a full tower
- **Full scale:** right-click an existing **[[Solar Power Tower]]** with a wrench to switch it into **Steam mode**. It then produces Steam directly from sunlight with no water needed at all

Build a 7×7 shell of **Turbine Casing** around a column of **Turbine Rotors**, fill each interior layer with **Turbine Blades** in a plus pattern, then pipe steam in from any side face. Brass Blades reach full efficiency with just one per arm; Andesite Blades are cheaper but waste more steam. The turbine can be built standing up or lying on its side, so it fits whatever space you have.

## True Endgame: Fusion Reactor

The **[[Fusion Reactor]]** dwarfs a Steam Turbine's output, but needs its own supply chain first:

1. Mine **[[Lithium and Beryllium|Lithium Ore]]** (any Overworld biome, Y=-32 to 32) or Mix Salt with Water over a superheated Blaze Burner for Lithium Dust directly
2. Smelt Lithium (and any bonus Beryllium Dust that comes along with it) into Ingots
3. Set up a second Mixer to turn Water and a Copper Ingot into **Deuterium** over a heated Blaze Burner
4. Craft a Fusion Reactor Core, then build the fixed 210-block Casing shell and 42-module Blanket band around it
5. Pipe Deuterium and feed Lithium Dust into the Core, and place a lever anywhere on the outer shell to throttle it up

Mix Lithium Breeder and Beryllium Reflector modules in the Blanket band to land wherever you want between steady/efficient and hot/high-output - see [[Fusion Reactor]] for the exact numbers.

Check the **[[Achievements]]** tab for a guided checklist through the whole mod, from your first Salt to a running Steam Turbine and, eventually, a Fusion Reactor.