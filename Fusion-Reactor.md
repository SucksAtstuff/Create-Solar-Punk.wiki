# Fusion Reactor

The Fusion Reactor is the mod's endgame power source. It fuses **Deuterium** with **Lithium Dust** or **Tritium Capsules** into enormous amounts of **Steam**: enough to run three to eight full-size [[Steam Turbine]]s from one reactor.

![Fusion Reactor](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/nuclear_fusion_reactor.png)

## Parts

| Part | Recipe |
|------|--------|
| **Fusion Reactor Core** | Mechanical Crafting, see below |
| **Fusion Reactor Casing** | Use a Netherite Ingot on a Block of Copper (by hand or with a Deployer) |
| **Fusion Reactor Casing Glass** | Use Glass on a Fusion Reactor Casing. Works exactly like Casing |
| **Lithium Breeder Module** | Mechanical Crafting: 8 Lithium Ingots around a Fluid Tank, makes 2 |
| **Beryllium Reflector Module** | Mechanical Crafting: 8 Beryllium Ingots around a Copper Sheet, makes 2 |

![Fusion Reactor Casing](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/fusion_reactor_casing.png) ![Fusion Reactor Casing Glass](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/fusion_reactor_glass_casing.png)

![Lithium Breeder Module recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/lithium_breeder_module.png) ![Beryllium Reflector Module recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/beryllium_reflector_module.png)

**Core** (Mechanical Crafting, 5 wide and 3 tall):

![Fusion Reactor Core recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/fusion_reactor_core.png)

See [[Lithium and Beryllium]] for the metals and Deuterium.

## Building It

The reactor is always the same size: a sphere built around the Core.

![Fusion Reactor Core](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/nuclear_fusion_core.png)

| Layer | Distance from the Core | Shape | Blocks |
|-------|------------------------|-------|--------|
| **Casing shell** | 4 | Hollow sphere | 186 Casing |
| **Blanket** | 3 | Three rings around the Core | 42 modules |

- **Casing shell:** a hollow sphere of radius 4 around the Core. It's the same shape as WorldEdit's `//hsphere` with radius 4, or an online sphere generator, so you can copy it from either. Casing and Casing Glass can be mixed freely.
- **Blanket:** three flat rings at radius 3, one in each direction (like the lines of a gyroscope). Fill them with Lithium Breeder and Beryllium Reflector Modules in any mix.

![Fusion Reactor cutaway, with Lithium Breeder Modules on the left and Beryllium Reflector Modules on the right](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/fusion_reactor_cutaway.png)

*Half the shell removed to show the Blanket: Lithium Breeder Modules (green) on one side, Beryllium Reflector Modules (grey) on the other, with the Core in the middle.*

The easiest way to get it right is to watch the reactor's **Ponder scene**, or to look at it with goggles: they tell you whether it's complete.

The reactor checks its structure every 2 seconds. When it's complete, the Core hides and glowing rings appear in its place.

## Blanket Mix

The mix of modules in the Blanket decides how the reactor runs:

- **More Lithium Breeder Modules:** less Steam, but much less fuel per mB of Steam.
- **More Beryllium Reflector Modules:** much more Steam, but it burns fuel far faster.

Everything in between scales smoothly.

| Blanket | Steam | Deuterium used | Lithium Dust used | Full-size turbines it runs |
|---------|-------|----------------|-------------------|----------------------------|
| All Lithium | 67 mB/t | 67 mB/t | about 5 per second | 3 |
| Half and half | 118 mB/t | 202 mB/t | about 22 per second | 5 to 6 |
| All Beryllium | 168 mB/t | 336 mB/t | about 54 per second | 8 |

(At full throttle.)

## Fuel

### Deuterium

A fluid. Pipe it into **any Casing block**. The reactor holds 8,000 mB.

### Lithium Dust or Tritium Capsules

Insert them into **any Casing block** with a funnel, hopper or chute. The reactor always uses **Tritium Capsules first**, then falls back to Lithium Dust.

**Tritium Capsules** are made in a [[Particle Accelerator]] and are much better fuel:

- One capsule is worth 128 Lithium Dust, and it's made from only 32.
- Lithium gets wasteful as you add Beryllium Modules; Tritium doesn't, so it matters most in a Beryllium-heavy reactor.
- At full throttle, one capsule lasts about 24 seconds with an all-Lithium Blanket and about 5 seconds with an all-Beryllium one.

A burnt capsule comes back as an **Empty Fuel Capsule**. Take the empties out with a funnel or hopper and refill them in the accelerator.

### Breeding Tritium

While the reactor burns Lithium Dust, its **Lithium Breeder Modules** slowly refill Empty Fuel Capsules left inside it. With an all-Lithium Blanket at full throttle that's about one capsule every 20 minutes. Take the full capsules out with a funnel or hopper. It's a slow bonus, not a replacement for the accelerator.

### Making Empty Fuel Capsules

Crafting: Iron Sheet, Glass Pane, Iron Sheet in a column makes 4.

![Empty Fuel Capsule recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/empty_fuel_capsule.png)

## Throttle

The Core is sealed inside, so you control the reactor with **redstone on the outside**. The strongest redstone signal on any Casing block sets the throttle:

- **No signal:** the reactor idles and uses no fuel.
- **Signal 15:** full power.
- **Anything in between:** that fraction of full power.

A lever is enough for on/off. A comparator or analog lever gives finer control.

## Pipes and Tanks

Connect to **any Casing block**.

| Tank | Size | |
|------|------|---|
| Deuterium | 8,000 mB | in |
| Steam | 16,000 mB | out |

If the Steam tank fills up, the reactor stops until you pipe some out.

## Info

- Goggles on any Casing block show whether it's complete, the module counts, Steam output, fuel use and breeding efficiency. They show what it's actually doing, so a stalled reactor reads 0.
- It works as a [[Display Link|Display Links]] source from any Casing block: status (including why it stopped), Steam output, throttle, Deuterium, Steam tank, Lithium supply and Tritium supply.
- It hums while running, with its own startup and shutdown sounds.
- Breaking the Core drops everything inside it.
- Bringing one online earns the "A Star in a Bottle" advancement.
