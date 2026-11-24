# Bioreactor

The Bioreactor is a glass tank of green algae that turns **Water** and **sunlight** into [[Biomass]] and **Oxygen**. It needs no farm and no fuel: once the culture is going, it keeps itself alive as long as it has Water and sun.

![A Bioreactor on its Base](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/bioreactor.png)

## Crafting

**Bioreactor** (the glass, makes 2) and **Bioreactor Base** (the aerator underneath):

![Bioreactor recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/bioreactor_top.png) ![Bioreactor Base recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/bioreactor_base.png)

## Building It

A Bioreactor is two parts:

- A layer of **Bioreactor Base** blocks on the bottom.
- A tank of **Bioreactor** glass on top, with the **same footprint** as the Base: a 2×2 tank stands on a 2×2 Base.

The glass joins up like Create's Fluid Tanks, up to **3×3 wide and 8 tall**. Placing glass onto an existing tank fills in the whole layer at once if you have enough blocks. It only runs with Base blocks under every block of the tank, and the **top of the tank needs open sky**.

## Starting a Culture

1. Fill the tank with **Water**, through any side of the glass or the Base.
2. Add **Kelp** or **Seagrass**, by hand or with a Funnel or Hopper on the Base. It turns 250 mB of the Water into **Algae Culture**.
3. In sunlight the culture spreads through the rest of the Water, a little faster the more there is. Culture sits at the bottom of the tank and Water above it.

You can also pour or pipe Algae Culture straight in, so one running Bioreactor can start another right away: pipe culture out of the glass of one into the next.

## How It Works

While the sun is on the top, the algae make Biomass and give off Oxygen. Output depends on the **top surface area**, so wider is better; height only adds tank space (more culture to keep it going).

| Tank width | Biomass per minute, noon sun | With Rich Fertilizer |
|------------|------------------------------|----------------------|
| 1×1 | 0.7 | 1.3 |
| 2×2 | 2.7 | 5.3 |
| 3×3 | 6 | 12 |

- It runs at half speed in the morning and evening and in the rain, and stops at night unless it has Grow Lamps (below).
- Each Biomass uses up 250 mB of culture, which regrows from the Water, so keep the Water topped up.
- Each Biomass gives off **250 mB of Oxygen**. Pump it out of the Base for a [[Fuel Cell]] stack, or burn it in a [[Biomass Gasifier]] or [[Biofuel Engine]] for more power. If the Oxygen tank is full, the extra is vented from the top with a hiss and a puff of air, and the Bioreactor keeps going.
- It stops when the Base's Biomass slot is full (one stack).

## Grow Lamps at Night

![A Bioreactor at night with Grow Lamps on its sides](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/bioreactor_night.png)

Lit [[Grow Lamp]]s touching the sides of the tank, or hanging above its top, stand in for the sun. Each lamp lights one block of the top surface at **half of noon sun**, so one lamp per block of footprint (4 for a 2×2, 9 for a 3×3) keeps it running at morning speed all night. Fewer lamps give less. Whichever is brighter, the sun or the lamps, is what counts, so lamps don't add to daylight.

Lamps hung above the top shade it from the sun, so put them on the sides if you want it to keep its daytime speed.

## Fertilizer

Pipe **Fertilizer** or **Rich Fertilizer** into the Base to speed it up:

| Nutrient | Speed | Used per Biomass |
|----------|-------|------------------|
| Fertilizer | ×1.5 | 100 mB |
| Rich Fertilizer | ×2 | 100 mB |

That closes the loop: burn Biomass in a [[Biomass Gasifier]], mix the [[Biochar]] into Fertilizer, and feed it back to the algae for more Biomass.

## Pollution

With [[Global Warming]] on, a running Bioreactor cleans pollution out of **its own chunk**: 4 per second for each block of top surface in full sun (36 per second for a 3×3).

## Comparators and Display Links

- A Comparator on the **glass** reads how much of the tank is Algae Culture.
- A Comparator on the **Base** reads how full the Biomass slot is.
- A Display Link on the glass can show Biomass per minute, the light level and the culture level. See [[Display Links]].

## Ports

| Part | Takes in | Gives out |
|------|----------|-----------|
| Glass (any side but the top) | Water, Algae Culture | Algae Culture |
| Base (any side but the top) | Water, Algae Culture, Fertilizer, Rich Fertilizer, Kelp, Seagrass | Oxygen, Biomass |

A pump pulling from the Base gets Oxygen, and one pulling from the glass gets culture, so the pipes sort themselves out. Right-click the Base with an empty hand to take the Biomass out.

## Info

- Each glass block holds **8,000 mB**, shared by Water and culture. The Oxygen and Fertilizer tanks hold 4,000 mB per block of footprint.
- Goggles on the glass or the Base show the size, light (and how many Grow Lamps), Biomass per minute, pollution cleaned and the tanks.
- Bubbles rise and specks of algae drift through the culture while it's running, and it bubbles quietly.
- The numbers above are the defaults; they're in the `bioreactor` section of the config.
