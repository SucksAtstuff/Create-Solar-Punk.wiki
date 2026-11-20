# Electric Motor

The Electric Motor turns **Forge Energy (FE)** back into **rotational force**. Run your Create machines off a roof of solar panels, anywhere your [[Wires]] reach.

![An Electric Motor powered over a wire by a Brass Solar Panel](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/electric_motor.png)

## Crafting

Mechanical Crafting:

![Electric Motor recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/electric_motor.png)

## Using It

1. Place it against the side of the block you want to drive: the shaft points into the block you clicked. Placed on the floor, the shaft points away from you. Sneak while placing to turn it around. The shaft is always horizontal.
2. Feed it FE from **any face**: a [[Brass Solar Panel]] touching it, or a Wire Connector on it.
3. Set the speed on its value box, like Create's Creative Motor, up to **64 RPM**. Negative speeds turn the other way.

The speed picker shows the FE cost of each speed.

## Power Use

| | Per RPM | At 16 RPM | At 64 RPM |
|---|---------|-----------|-----------|
| FE used | 4 FE/t | 64 FE/t | 256 FE/t |
| Stress capacity | 128 SU | 2,048 SU | 8,192 SU |

- It uses its full FE cost **whatever the load**, even with nothing attached.
- Both the cost and the stress capacity go up evenly with speed, so gearing up or down gives no advantage: set the speed you need.
- One [[Brass Solar Panel]] at noon runs it at 16 RPM, half an [[Andesite Solar Panel]]'s stress capacity.

## Running Short

The motor holds about one second of power. If a tick's FE isn't there it **stops**, and only starts again once it has a little saved up, so a weak supply makes it stutter rather than slow down.

Goggles show how much FE came in over the last second. If that's less than it uses, they also show the **fastest speed your supply can hold**. Turn it down to that and it runs steadily.

## Config

Under `machines.electric_motor`: `max_rpm`, `su` (stress capacity per RPM) and `fe_per_rpm`.
