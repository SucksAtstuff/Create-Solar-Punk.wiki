# Kinetic Sprinkler

The Kinetic Sprinkler waters farmland and speeds up crops below it. With Water it waters fields and gives crops extra growth; with [[Fertilizer|Biochar]] it applies bone meal to everything in range every second.

## Crafting

![Kinetic Sprinkler recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/kinetic_sprinkler.png)

## Using It

Place the sprinkler **above** your crops and pipe Water or Fertilizer into it. It doesn't need rotational power; it runs whenever it holds fluid.

Once a second, it uses **100 mB** of fluid and goes over a **5×5 area** centered on itself, looking up to **5 blocks down** in each column:

- **Farmland** gets fully watered.
- **Crops, saplings and other plants that take bone meal:**
  - with **Water**, they get an extra random growth tick, like a free chance to grow;
  - with **Fertilizer**, they get bone meal, so they grow every second.

### Rich Fertilizer

**Rich Fertilizer** (brewed in a [[Fermentation Vat]]) works like Fertilizer, but reaches **one block further** (a 7×7 area) and lasts **twice as long** (50 mB per second).

| Stat | Value |
|------|-------|
| Area | 5×5 |
| Reach below | 5 blocks |
| Fluid use | 100 mB per second |
| Tank | 4,000 mB |

![Kinetic Sprinkler running on Water](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/sprinkler_water.png)

![Kinetic Sprinkler running on Fertilizer](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/sprinkler_fertiziler.png)

Water particles show it's running on Water; green sparkles mean Fertilizer.

## Tips

- A sprinkler on Fertilizer is a great way to grow crops for [[Biomass]].
- The area and fluid use can be changed in the config under `machines.kinetic_sprinkler`.
