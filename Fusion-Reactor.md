# Fusion Reactor

The Fusion Reactor is the mod's endgame capstone: a fixed-size spherical multiblock that converts **Deuterium** and **Lithium Dust** directly into a huge amount of **Steam** - far more than any single [[Steam Turbine]] can use on its own, so it's meant to feed a whole bank of them. Building one and bringing it online earns the "A Star in a Bottle" advancement.

## Structure

Unlike the Steam Turbine, the reactor doesn't scale up or down - it's always the same one size, built around a **Fusion Reactor Core** placed at the center:

| Layer | Distance from Core | Shape | Blocks required |
|-------|--------------------|-------|------------------|
| Casing shell | 4 | full sphere | 210 |
| Blanket band | 3 | three great-circle rings only | 42 |

- **Casing shell**: fill every position on the outer shell with **Fusion Reactor Casing** (or **Fusion Reactor Casing Glass** for a see-through wall - it counts the same as regular Casing)
- **Blanket band**: fill every position on the three ring bands one layer in with **Lithium Breeder Module** and/or **Beryllium Reflector Module**, in whatever mix you want

Everything strictly inside the blanket band is left hollow - that's deliberate, it's what keeps the Core's floating-ring effect visible from outside once the reactor is formed. The Core itself visually disappears once the structure is complete; what's left floating at the center is glowing rings and crackling energy.

The reactor rescans its structure every 2 seconds. As soon as the shell is fully sealed and the band is fully filled with some mix of the two module types, it lights up.

## Crafting

| Block | Recipe |
|-------|--------|
| Fusion Reactor Core | 3×3 shaped: Lithium Ingot / Beryllium Ingot / Lithium Ingot (top and bottom rows alternating), Netherite Ingot center |
| Fusion Reactor Casing | Apply a Netherite Ingot to a Copper Block (right-click, or a Deployer) |
| Fusion Reactor Casing Glass | Apply Glass to a Fusion Reactor Casing |
| Lithium Breeder Module | Mechanical Crafting: 6 Lithium Ingot → 2 modules |
| Beryllium Reflector Module | Mechanical Crafting: 6 Beryllium Ingot → 2 modules |

See [[Lithium and Beryllium]] for where the ingots come from.

## Blanket Ratio

The mix of Lithium Breeder Modules to Beryllium Reflector Modules in the band is the reactor's main tuning knob, interpolating smoothly between two extremes:

| Blanket | Steam output (42 modules) | Fuel cost per mB Steam | Breeding efficiency |
|---------|----------------------------|--------------------------|-----------------------|
| 100% Lithium | ~67 mB/t | 1 mB Deuterium + 1 mB Lithium-equivalent | 100% |
| 100% Beryllium | ~168 mB/t | 2 mB Deuterium + 4 mB Lithium-equivalent | 50% |

- **More Lithium** breeds Tritium more efficiently for a lower, steadier Steam output and less fuel burned per mB produced
- **More Beryllium** burns fuel faster for a much higher raw Steam output, at a worse fuel-to-steam ratio

Everything between the two extremes scales linearly with the Lithium:Beryllium ratio - there's no reason to build an all-or-nothing blanket, mix modules to land wherever on that curve suits your fuel supply.

## Fuel

- **Deuterium** - a fluid, piped into any face of the shell. Made by Mixing Water with an overheated Copper Ingot (250 mB Deuterium per 1000 mB Water, Copper Ingot returned unconsumed)
- **Lithium Dust** - an item, inserted into the reactor's single input slot. See [[Lithium and Beryllium]] for how to get it

The reactor draws whichever fuel is scarcer - if you run out of one, output throttles down rather than wasting the other.

## Throttling

The Core sits buried at the exact center, sealed off once the reactor is built, so there's no way to reach it directly. Instead, a **redstone signal anywhere on the exterior Casing shell** throttles the whole reactor: no signal at all means it idles and pulls no fuel, while a lever or comparator at full strength (15) means full throttle. Anything in between scales output linearly.

## Fluid I/O

| Tank | Capacity | Fill | Drain |
|------|----------|------|-------|
| Deuterium | 8,000 mB | any shell face | - |
| Steam | 16,000 mB | - | any shell face |

## Goggles

Right-click any Casing block with Engineer's Goggles to see the linked Core's status: formed/incomplete, current Lithium/Beryllium module count, Steam output, Deuterium/Lithium fuel draw, and breeding efficiency - all live, not theoretical maximums, so a stalled or unthrottled reactor honestly reads as producing nothing.