# Crystallizer

The Crystallizer is a brass-tier machine that quenches **Molten Salt** with **Water**, crystallizing it back into **Salt** and flashing off a bit of **Steam** as a byproduct. It's a much faster bulk alternative to the [[Solar Heater]]'s slow passive evaporation trickle - and unlike the Heater, it works day or night, since cooling doesn't need sunlight.

## Crafting

| Recipe | Result |
|--------|--------|
| 4 Brass Ingot (corners) + 2 Glass Pane + 2 Brass Casing + 1 Fluid Tank (center), 3×3 shaped | 1 Crystallizer |

## Default Recipe

| Input A | Input B | Result | Byproduct | Time |
|---------|---------|--------|-----------|------|
| 100 mB Molten Salt | 50 mB Water | 4 Salt | 25 mB Steam | 100 ticks (5s) |

Pipe both fluids in from any side - inputs aren't tied to specific faces, the machine just needs both tanks filled. Collect Salt from the output slot (a hopper underneath works fine) and Steam from any face.

## Fluid I/O

| Tank | Capacity | Fill | Drain |
|------|----------|------|-------|
| Input A | 4,000 mB | any face | - |
| Input B | 4,000 mB | any face | - |
| Byproduct output | 4,000 mB | - | any face |

All three tank capacities share one config option and scale together.

## Recipe-Driven

The Crystallizer runs off its own dedicated recipe type: two fluid inputs (Input B and the byproduct are both optional) and an item result. This isn't hardcoded to Molten Salt - modpacks and datapacks can register additional recipes for the same machine without any code changes, and anything registered shows up in JEI automatically.