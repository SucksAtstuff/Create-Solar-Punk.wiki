# Particle Accelerator

The Particle Accelerator is a ring of glass pipes, powered by rotation, that smashes items together into rarer materials. Two beams race around the ring in opposite directions, speed up as the recipe goes on, and collide in the Input when it finishes.

It's the main source of **Tritium Capsules** for the [[Fusion Reactor]], and bigger rings unlock Diamonds, Echo Shards and Netherite Scrap. Smaller rings make Slime Balls, Beryllium Dust and Glowstone Dust.

## Parts

### Electromagnet Coil

**Sequenced assembly**, starting from a Lightning Rod, repeated 3 times:

1. Deploy a Copper Sheet
2. Deploy a Copper Sheet
3. Press
4. Deploy an Electron Tube

![Electromagnet Coil sequenced assembly](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/electromagnet_coil.png)

### Superconducting Coil

**Sequenced assembly**, starting from an Electromagnet Coil, repeated 4 times:

1. Deploy a Beryllium Ingot
2. Fill with 250 mB of Deuterium
3. Press
4. Deploy a Lithium Ingot

It succeeds 90% of the time. A failed one gives back an Electromagnet Coil, a Beryllium Nugget or a Lithium Nugget.

![Superconducting Coil sequenced assembly](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/superconducting_coil.png)

### Particle Accelerator Pipe

**Mechanical Crafting**, makes 8:

![Particle Accelerator Pipe recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/particle_accelerator_pipe.png)

### Particle Accelerator Input

**Mechanical Crafting:**

![Particle Accelerator Input recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/particle_accelerator_input.png)

## Building the Ring

1. Place one **Particle Accelerator Input**. It's part of the ring, like a pipe with a machine built in.
2. Build a **closed loop of pipes** that starts and ends at the Input, all on the **same level**.

One pipe item places every shape: **straight**, **bend** (both directions) and **diagonal**. Hold **Alt** (Create's Toolbelt key) with a pipe in hand to pick the shape. Pipes turn to connect to the pipes next to them as you place them, and a Wrench turns them by hand.

Use bends and diagonals to round off the corners: a bend turns a straight pipe 45° into a diagonal, and another bend turns it back. The ring's Ponder scene shows a complete build.

![A Particle Accelerator ring big enough for Tritium Capsules, seen from above](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/tritium_sized_particle_accelerator.png)

*A ring big enough for Tritium Capsules, seen from above. The Input is at the bottom, and each corner is a bend, a diagonal and another bend.*

A ring can only have **one Input**. Goggles on the Input say whether the ring is closed and how big it is.

### Ring Size

The ring's **diameter** is the shorter side of the area it covers. A ring that spans 9 blocks east to west and 12 north to south has a diameter of 9.

## Power

Connect rotation to the **bottom** of the Input. Each recipe has a **minimum speed**, and draws stress while it's running:

- Running **faster** than the minimum crafts faster, but uses more stress.
- A **bigger ring** than the recipe needs also uses more stress.

## Recipes

| Result | Ingredients | Min. diameter | Min. speed | Time at min. speed | Stress at min. size and speed |
|--------|-------------|---------------|------------|--------------------|-------------------------------|
| Leather | 16 Rotten Flesh | 5 | 64 RPM | 10 s | 4,096 SU |
| Slime Ball | 16 [[Biomass]] | 5 | 64 RPM | 10 s | 4,096 SU |
| Beryllium Dust | 8 Lithium Dust | 9 | 128 RPM | 20 s | 16,384 SU |
| 2 Glowstone Dust | 4 Redstone, 1 Lithium Dust | 9 | 128 RPM | 20 s | 16,384 SU |
| Tritium Capsule | 32 Lithium Dust, 4 Beryllium Ingots, 1 Empty Fuel Capsule | 9 | 128 RPM | 30 s | 16,384 SU |
| Diamond | 64 [[Biochar]] | 15 | 128 RPM | 40 s | 24,576 SU |
| Echo Shard | 8 Sculk, 4 Amethyst Shards | 15 | 128 RPM | 40 s | 24,576 SU |
| Netherite Scrap | 16 Gold Ingots, 16 Netherrack, 4 Nether Quartz | 21 | 192 RPM | 60 s | 32,768 SU |

![Beryllium Dust in the Particle Accelerator](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/beryllium_dust_particle_accel.png) ![Tritium Capsule in the Particle Accelerator](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/tritium_capsule.png)

Empty Fuel Capsules: Iron Sheet, Glass Pane, Iron Sheet in a column makes 4. The [[Fusion Reactor]] gives them back after burning a Tritium Capsule.

Modpacks and datapacks can add their own recipes (`solarpunk:particle_accelerator`, see [[Custom Recipes]]). They show up in JEI.

## Items In and Out

The Input has 9 input slots and 9 output slots. Like a Basin, it doesn't matter which slots you put things in or in what order.

- Items go in and come out through the **cap** (the side with the filter slot), the **side opposite the cap**, and the **top**. You can feed one face and empty another with funnels, hoppers or chutes.
- Automation can only put items in the input slots and only take items from the output slots.
- **Filter slot:** put an item on the cap's filter to make only that recipe. Without a filter, it makes the first recipe its contents match.
- If the output slots are full, it waits.

## Why It Isn't Working

Goggles on the Input tell you:

| Message | Fix |
|---------|-----|
| Ring not closed | Find the gap in the loop. |
| More than one Input | Remove the extra Input. |
| Ring partly unloaded | Stay closer so the whole ring is loaded. |
| Ring too small | The recipe needs a bigger diameter. Goggles say how big. |
| Too slow | Speed up the rotation. Goggles say the minimum. |
| Overstressed | Add more stress capacity to the network. |

## Info

- The ring hums higher as the beams speed up, and you can hear them collide.
- Breaking the Input drops everything inside it.
- It works as a [[Display Link|Display Links]] source: status, current recipe and progress.
