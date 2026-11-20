# Solar Power Tower

The Solar Power Tower is a large multiblock that collects sunlight reflected by a field of [[Solar Mirror]]s and turns Water into **Molten Salt** or **Steam** at a scale no [[Solar Heater]] can match.

![Max-size Solar Power Tower](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/max_solar_power_tower.png)

## Crafting

Made in a **Mechanical Crafter**, and gives **2 blocks** per craft:

![Solar Power Tower recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/solar_power_tower.png)

## Building the Tower

Tower blocks join up like Create's Fluid Tanks: place them in a square and stack them up. When you place a tower block onto an existing tower, it fills in the **whole layer** at once if you have enough blocks in your inventory.

| Footprint | Max height |
|-----------|------------|
| 1×1 | 5 |
| 2×2 | 10 |
| 3×3 | 20 |

**Minimum working size:** a **3×3 footprint, at least 3 blocks tall**. Smaller towers can be built but don't produce anything. (Modpacks can lower this in the config under `multiblocks`.)

![Minimum-size Solar Power Tower](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/minimum_solar_power_tower.png)

## When It Works

- The **top of the tower** needs an open view of the sky.
- It only works during the **day**.
- **Rain and thunderstorms stop it.**
- It needs **Water** piped in, in both modes.

## Modes

Right-click the tower with a **Wrench** to switch between the two modes. Switching **empties the output tank**, so pick one and stick with it.

| Mode | Makes | Use it for |
|------|-------|------------|
| Molten Salt | Molten Salt | [[Heat Battery]] banks under Create boilers |
| Steam | Steam | [[Steam Turbine]]s |

![Molten Salt mode](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/molten_salt_solarpowertower.png) ![Steam mode](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/steam.png)

## Solar Mirrors

The tower needs [[Solar Mirror]]s around it to produce anything. Place them on the ground nearby; each one links on its own if it has open sky above it and a clear line of sight to the tower. The tower looks for new mirrors every 2 seconds.

### Search Radius

Taller towers reach mirrors further away:

```
radius = 4 + 2 × height   (max 24 blocks)
```

Any tower 10 or more blocks tall reaches the full 24 blocks. A tower tracks at most **128 mirrors**.

### Mirror Efficiency

Each tower has an **ideal number of mirrors**, which grows with its search radius. At 24 blocks it's 128.

- **Fewer mirrors than ideal:** efficiency rises evenly from 0% to 100%.
- **The ideal number:** 100%.
- **More than ideal:** efficiency drops again, reaching 0% at twice the ideal number.

| Tower height | Search radius | Ideal mirrors |
|--------------|---------------|---------------|
| 3 | 10 blocks | 53 |
| 5 | 14 blocks | 75 |
| 7 | 18 blocks | 96 |
| 10+ | 24 blocks | 128 |

For any tower 10+ tall, the 128-mirror tracking limit is the same as the ideal count, so you can't add too many.

## Output

Output depends on the footprint, how close the tower is to its max height, and mirror efficiency. Height matters more than you'd expect: a tall tower makes far more than a short one with the same footprint.

```
base = width² × (height / max height)^1.5 × mirror efficiency
Molten Salt = base × 2       Steam = base × 14/3     (mB per tick)
```

**Water use:** every mB of Molten Salt costs **width² mB of Water**, and every mB of Steam half that (boiling brine leaves far more steam than salt). A 3×3 tower uses 9 mB of Water per mB of Molten Salt, or 4.5 per mB of Steam.

| Tower | Molten Salt | Steam | Water used (Salt / Steam mode) |
|-------|-------------|-------|--------------------------------|
| 3×3, 3 tall | 1.0 mB/t | 2.4 mB/t | 9 / 11 mB/t |
| 3×3, 10 tall | 6.4 mB/t | 14.8 mB/t | 57 / 67 mB/t |
| 3×3, 20 tall | **18 mB/t** | **42 mB/t** | 162 / 189 mB/t |

(All with 100% mirror efficiency in clear daylight.)

A max-size tower:
- in **Steam mode**, runs one full-size [[Steam Turbine]] day and night, as long as you have tank space to store the extra Steam made by day.
- in **Molten Salt mode**, keeps 9 [[Heat Battery]]s (one full-size boiler) Superheated through the night, as long as you have tank space to store the extra made by day.

Plan your water supply early: a max-size tower drinks a lot of it.

## Pipes

Pipe Water into any side of the tower, and take Molten Salt or Steam out of any side. Every tower block holds 8,000 mB of Water and 8,000 mB of output.

## Info

- A gauge on the side shows the water level.
- The texture changes when it's running, and again when mirrors are linked.
- Goggles show the mirror count, efficiency, output rate and tanks.
- It works as a [[Display Link|Display Links]] source: mirror efficiency, mirror count and output rate.

## Seasons and Space

With [[Serene Seasons|Compatibility]], output changes with the season. In space with [[Create: Cosmonautics|Compatibility]], the tower follows the real sun and never gets rained on.
