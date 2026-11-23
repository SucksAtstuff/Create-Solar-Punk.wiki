# Fuel Cell

A Fuel Cell stack burns **Hydrogen** and **Oxygen** back into **Forge Energy (FE)** and **Water**. With an [[Electrolyzer]], it turns daytime solar power into stored gas and back into power at night.

![A Fuel Cell stack between two End Plates](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/fuel_cell.png)

## Crafting

**Fuel Cell** (makes 2; Charcoal works too) and **End Plate**:

![Fuel Cell recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/fuel_cell.png) ![End Plate recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/end_plate.png)

## Building a Stack

A stack is a straight row of **Fuel Cells** with an **End Plate** at each end:

```
End Plate - Fuel Cell - Fuel Cell - ... - End Plate
```

- Up to **16 Fuel Cells** in a row. More cells make more power.
- The row can run in any direction, even straight up.
- Place each End Plate by clicking the Fuel Cell at the end of the row, so it faces away from the cells.

The stack forms by itself once both plates are in place. Goggles on an End Plate show whether it's formed and how many cells it has.

## Ports

Each End Plate has two ports, with arrows on top showing which way they go:

- The port with the arrow pointing **in** takes **Hydrogen** or **Oxygen**.
- The port with the arrow pointing **out** gives **Water**.

Right-click an End Plate with a **Wrench** to turn it a quarter turn around the stack, so its ports can point whichever way your pipes come from.

A Create pipe only carries one fluid, so pipe **Hydrogen into one End Plate and Oxygen into the other**. The stack shares them. Buckets work on either plate.

**FE** comes out of any face of the End Plates or the Fuel Cells. It pushes power into blocks touching the End Plates, and a Wire Connector can go on any plate or cell.

## Numbers

Each Fuel Cell, per tick:

| Uses | Makes |
|------|-------|
| 1 mB of Hydrogen and 0.5 mB of Oxygen | 13 FE and 1 mB of Water |

That's about **two thirds** of the FE the Electrolyzer used to make the gas. One Electrolyzer keeps two Fuel Cells running.

A stack stops when it runs short of either gas, when its Water tank is full (pipe it out), when its FE store is full, or while **either End Plate has a redstone signal**, so you can turn it off when you don't need it. Each tank holds 4,000 mB.

## Config

Under `machines.fuel_cell`: `hydrogen_per_tick`, `fe_per_tick`, `max_length` and `tank_mb`.
