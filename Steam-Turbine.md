# Steam Turbine

The Steam Turbine is a multiblock that converts piped-in **Steam** into rotational force (SU). It is fed by a [[Solar Power Tower]] in Steam mode or a [[Firebox Boiler]].

## Building the Turbine

Build a **7×7 shell** of **Turbine Casing** (or **Turbine Casing Glass**) around a column of **Turbine Rotor** blocks running down the center. Fill each interior layer around a rotor with **Turbine Blades** in a plus pattern - two blades per arm, four arms per layer.

The turbine can be built along **any of the three axes**:

- **Vertical (Y axis)** - the standard orientation, shell rises straight up
- **Horizontal (X or Z axis)** - build the same 7×7 shell lying on its side, along the East/West or North/South axis

Both orientations work identically: pipe steam in from any side face of the shell, rotational power exits from the end of the rotor column (the top, for a vertical build), and condensate water drains from the opposite end.

| Stat | Value |
|------|-------|
| Shell footprint | 7×7 |
| Blades per arm for 100% efficiency | 1 Brass, or more Andesite (see below) |

![Minimum Steam Turbine](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/minimum_steam_turbine.png)

## Turbine Casing

Craft **Turbine Casing** by right-clicking a **Block of Industrial Iron** with a **Zinc Ingot**, or by running the same combination through a Deployer. Right-click a Turbine Casing with **Glass** (or a Deployer holding glass) to get **Turbine Casing Glass**, letting you see the blades spinning inside.

## Turbine Blades

Blade type determines how efficiently steam is converted to power:

- **Andesite Turbine Blade** - cheap, but wastes more steam per unit of power
- **Brass Turbine Blade** - reaches 100% efficiency with just **one blade per arm**; squeezes the most power out of every bucket of steam

Mixing blade types across arms and layers is fine - efficiency scales smoothly between the two extremes.

![Mixed Turbine Blades](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/mixed_turbine_blades.png)

Both blade types are made with Create's Mechanical Crafting: 6 casings arranged in an L shape (4 across the top row, 2 more under the first two) yields 2 blades per craft:

| Blade | Crafted from |
|-------|--------------|
| Andesite Turbine Blade | Andesite Casing (mechanical crafting) |
| Brass Turbine Blade | Brass Casing (mechanical crafting) |

## Production

Bigger turbines (more rotor layers stacked between the master rotor and the cap) generate more of everything - taller (or, for a horizontal build, longer) turbines both produce more SU and consume more steam.

- **Speed**: scales with structure height, capped at **64 RPM**
- **Stress capacity**: scales with structure height and **blade efficiency** - 10% of the base value with no blades at all, up to 100% with a full set of Brass Blades (one per arm, every layer)
- **Steam consumption**: scales with structure height; less-efficient blade mixes waste more steam per layer for the same output. A fully built turbine at full Brass efficiency consumes roughly 21 mB/t, matching one max-size Solar Power Tower in Steam mode at noon
- **Condensate water**: produced at a ratio of 10 mB steam consumed → 1 mB water. Condensate drains from the bottom (or the negative end, for horizontal builds)

If the condensate tank fills up completely, the turbine shuts down until it's piped out - keep a drain connected.

## Fluid I/O

| Tank | Capacity | Fill | Drain |
|------|----------|------|-------|
| Steam | 16,000 mB | any side face | - |
| Condensate | 8,000 mB | - | bottom / negative end |

## Wrench Behaviour

Sneak + right-click any turbine block with a Create wrench to break the whole multiblock and collect its blocks.

## Compatibility: Northstar Redux

With **Create: Northstar Redux** installed, the turbine can also burn its **Liquid Hydrogen** as an alternative fuel, at the same rate as Steam. Pipe it in the same way you would Steam - just not both at once, the Steam tank has to fully drain before switching fuels.