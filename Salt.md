# Salt

Salt is the primary fuel source for the solar heat chain.

## Obtaining

**World Generation**

Salt deposits spawn underground in desert, badlands, and savanna biomes between Y=48 and Y=90. They generate in veins of up to 20 blocks, replacing sand, sandstone, red sandstone, and terracotta. Any pickaxe can mine them.

**Crafting**

| Recipe | Result |
|--------|--------|
| 9 Salt (3×3) | 1 Salt Block |
| 1 Salt Block (shapeless) | 9 Salt |

**Solar Heater Evaporation**

Pipe water into a [[Solar Heater]]: it evaporates 250 mB of water every 200 ticks (10 seconds) of sunlight, producing 1 salt crystal into the output slot.

## Uses

| Input | Output | Where |
|-------|--------|-------|
| 1 Salt | 100 mB Molten Salt | [[Solar Heater]] |
| 1 Salt Block | 1000 mB Molten Salt | [[Solar Heater]] |

---

# Molten Salt

Molten Salt is the fluid form of salt, produced by melting solid salt in a [[Solar Heater]] or by running a [[Solar Power Tower]]. It is the primary heat transfer medium in the solar heat chain.

## Obtaining

| Method | Rate |
|--------|------|
| [[Solar Heater]] (salt item) | 100 mB per salt, over 200 ticks |
| [[Solar Heater]] (salt block) | 1000 mB per salt block, over 200 ticks |
| [[Solar Power Tower]] (1x1, full mirrors) | up to 1 mB/tick |
| [[Solar Power Tower]] (2x2, full mirrors) | up to 4 mB/tick |
| [[Solar Power Tower]] (3x3, full mirrors) | up to 9 mB/tick |

## Uses

Pipe Molten Salt into a [[Heat Battery]] to store thermal energy. The Heat Battery then heats an adjacent Create boiler passively. Molten Salt cannot be used directly in any crafting recipe.

## Storage and Transport

Molten Salt behaves like any other fluid - it can be stored in tanks, piped with fluid pipes, and moved with mechanical pumps. It has no special temperature behaviour outside of the Heat Battery.