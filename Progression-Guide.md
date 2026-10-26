# Progression Guide

A suggested path through the mod. You don't have to follow it in order: the solar, biofuel and geothermal branches are independent, so start with whichever fits your world.

The recipes follow Create's own progression: early machines use basic Create parts, and later ones need sheets, sequenced assembly, Mechanical Crafters and Precision Mechanisms.

## Early Game

### First Power: Solar Panels

1. Craft an **[[Andesite Solar Panel]]** (Glass Panes, Iron Sheets, Andesite Alloy, a Shaft) and put it somewhere with open sky. At noon it gives 4,096 SU at 16 RPM.
2. Add a **[[Kinetic Battery]]** so your machines keep running after sunset. Give it a redstone signal at night to make it discharge.

### Lucky Find: Geothermal

Look for puffs of steam and smoke on the ground in **deserts, badlands and savannas**. That's a Geyser Vent. A **[[Geyser Cap]]** on top gives 16,384 SU at 32 RPM, forever, with no fuel.

### First Heat: Solar Heater

1. Dig for **[[Salt]]** under deserts, badlands and savannas (Y=48 to 90), or pipe Water into a Solar Heater to evaporate it.
2. Craft a **[[Solar Heater]]**, place it under open sky, and put Salt in it. In sunlight it melts into Molten Salt.
3. Craft a **[[Heat Battery]]**, put it **under** a Create Fluid Tank boiler instead of a Blaze Burner, and pipe the Molten Salt in.

### Early Steam

A **[[Firebox Boiler]]** (iron, a Furnace and a Bucket) burns any furnace fuel to turn Water into Steam. It's weak, but enough to start a small **[[Steam Turbine]]**.

## Biofuel Branch

This branch doesn't need the sun at all.

1. Grind leaves, crops, saplings or seeds into **[[Biomass]]** with Crushing Wheels or a Millstone. Leaves through Crushing Wheels work best.
2. Burn Biomass in a **[[Biomass Gasifier]]** for quick SU. Press Biomass into Pellets for longer burns.
3. For steady power, build a **[[Fermentation Vat]]** (at least 2×2 and 4 tall, ideally 3×3 and 16 tall), feed it Biomass and Water, and burn the Biofuel in **[[Biofuel Engine]]s**. A max-size vat runs 18 engines.
4. The Gasifier leaves **[[Biochar]]**. Mix it with Water into Fertilizer and pipe it into a **[[Kinetic Sprinkler]]** for fast-growing crops, which means more Biomass.

## Mid Game

### Electricity

Make **Photovoltaic Cells** by sequenced assembly and craft a **[[Brass Solar Panel]]** in a Mechanical Crafter for Forge Energy (FE).

### Solar Power Tower

The **[[Solar Power Tower]]** is the big solar upgrade.

1. Build at least a **3×3 tower, 3 tall**. Taller is much better: a 20-tall tower makes far more than a 10-tall one.
2. Pipe in **lots of Water**. A 3×3 tower uses 9 mB of Water per mB it makes.
3. Place **[[Solar Mirror]]s** on the ground around it, with open sky and a clear view of the tower. A tower 10+ tall wants 128 mirrors.
4. Choose a mode with a Wrench:
   - **Molten Salt** for a bank of [[Heat Battery]]s under Create boilers. A max-size tower keeps a full 9-battery boiler Superheated around the clock.
   - **Steam** for a [[Steam Turbine]]. A max-size tower runs one full-size turbine.

### Steam Turbine

Build a **[[Steam Turbine]]**: a 7×7 Casing tube with a floor, up to 20 blade layers, and a cap. One **Brass Blade** on each of the four arms of every layer gives 100% efficiency. A full-size turbine gives **344,064 SU**. Remember to pipe its Water out.

### More Salt

A **[[Crystallizer]]** turns Molten Salt and Water back into Salt quickly, day or night.

## Late Game

### Metals

1. Mine **Lithium Ore** anywhere in the Overworld between Y=-32 and Y=32, or mix Salt with Water over a superheated Blaze Burner for Lithium Dust directly.
2. Crush Raw Lithium for Lithium Dust and a chance of **Beryllium Dust**. Smelt both into ingots.
3. Mix Water with a Copper Ingot over a heated Blaze Burner for **Deuterium**. The ingot isn't used up.

See [[Lithium and Beryllium]].

### Fusion Reactor

1. Craft a **Fusion Reactor Core**, 186 **Casing** and 42 **Blanket Modules**.
2. Build the sphere around the Core (it's a WorldEdit `//hsphere` of radius 4, with three rings of modules inside). The Ponder scene shows the shape.
3. Pipe in Deuterium, insert Lithium Dust, and put a **redstone signal** on the shell to start it.
4. Pipe the Steam into a bank of [[Steam Turbine]]s: one reactor runs 3 to 8 of them, depending on your Lithium and Beryllium mix.

See [[Fusion Reactor]].

### Particle Accelerator

Build a **[[Particle Accelerator]]** ring for the materials you can't get otherwise:

- **Tritium Capsules**, the best fuel for the Fusion Reactor (ring diameter 9+)
- **Diamonds** from Biochar and **Echo Shards** from Sculk (diameter 15+)
- **Netherite Scrap** (diameter 21+)

## Optional: Global Warming

If your world has [[Global Warming]] turned on, every furnace, Blaze Burner, steam engine and fuel-burning machine pollutes the land around it. Plant trees and build **[[Biofilter]]s** to clean up, and lean on solar, geothermal and fusion power, which don't pollute.

Check the **[[Achievements]]** tab for a checklist of milestones along the way.
