# Display Links

Several Solarpunk machines work with Create's **Display Link**. Point a Display Link at the machine and connect it to a Display Board, Nixie Tubes or any other Create display to show its live stats.

| Machine | Link to | What it can show |
|---------|---------|------------------|
| [[Heat Battery]] | the battery | Charge %, heat level (Heated or Superheated) |
| [[Kinetic Battery]] | the battery | Charge % |
| [[Solar Power Tower]] | any tower block | Mirror efficiency %, number of linked mirrors, output rate (mB/s) |
| [[Fusion Reactor]] | any Casing block | Status (including why it stopped), Steam output (mB/s), throttle %, Deuterium level, Steam tank fill %, Lithium supply, Tritium supply |
| [[Particle Accelerator]] | the Input | Status (including why it isn't crafting), current recipe, progress % |
| [[Bioreactor]] | any glass block | Biomass per minute, light level %, culture level % |
| [[Greenhouse]] | the Greenhouse Controller | Status (sealed or not), plant count, growth speed |
| [[Biofilter]] | the Biofilter | **Chunk Pollution** (the raw number), **Pollution Level** (as a % of the decay threshold) |
| [[Electric Motor]] | the motor | **Electric Motor FE Use** (FE/t) |
| [[Andesite Solar Panel]] or [[Brass Solar Panel]] | the panel | **Sun Exposure**: how directly it faces the sun, as a %. **Sun Angle**: where the sun is, in degrees from straight up toward the East or West. **Sun Offset**: how far the panel is turned away from the sun (0° means facing it head on) |

Pick which stat to show in the Display Link's menu, like any other Create source.

Sun Offset is handy for lining up sun-tracking solar arrays on Create contraptions.

The Fusion Reactor's status is the most useful one to put on a sign: it tells you exactly what to fix, like "Out of Deuterium" or "Stalled: steam tank full".

## Comparators

Many of the same machines also give a Comparator signal:

| Machine | Signal |
|---------|--------|
| [[Andesite Solar Panel]], [[Brass Solar Panel]] | 0 while not generating, otherwise 1-15 by how directly it faces the sun |
| [[Biofilter]] | 0 in clean air, rising with its chunk's pollution up to 15 at the decay threshold |
| [[Greenhouse]] Controller | 0 while not sealed, otherwise stronger the faster plants grow (10 by default, 15 with bees) |
| [[Bioreactor]] | The glass by how much of the tank is algae, the Base by how full its Biomass slot is |
| Wire Switch, Redstone Wire Relay ([[Wires]]) | 15 while closed, 0 while open |
| [[Kinetic Battery]], [[Heat Battery]] | Charge |
