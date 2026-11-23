# Custom Recipes

Three Solarpunk machines use their own recipe types, so modpacks can add, change or remove their recipes:

| Recipe type | Machine |
|-------------|---------|
| `solarpunk:solar_heating` | [[Solar Heater]] (melting) |
| `solarpunk:crystallizing` | [[Crystallizer]] |
| `solarpunk:particle_accelerator` | [[Particle Accelerator]] |

New recipes show up in JEI. Everything else is either a Create recipe (crushing, mixing, compacting and so on, including Biomass, Fertilizer, Deuterium and the Lithium chain), which you change the usual Create way, or is built into the machine and can't be changed: Fermentation Vat output, Solar Heater evaporation, Solar Power Tower output, the Electrolyzer, Fuel Cell and Bioreactor, and the fuels generators burn.

## KubeJS

Solarpunk has no KubeJS plugin, so use `event.custom()` with the recipe's JSON. Put this in a server script, like `kubejs/server_scripts/solarpunk.js`, then run `/reload`.

### Solar Heating

One item melts into a fluid.

```js
ServerEvents.recipes(event => {
  event.custom({
    type: 'solarpunk:solar_heating',
    ingredient: { item: 'minecraft:netherrack' },   // or { tag: 'c:...' }, or a list of these
    result: { id: 'minecraft:lava', amount: 250 }
  }).id('kubejs:solar_heating/netherrack_to_lava')
})
```

### Crystallizing

One or two fluids make an item, with an optional leftover fluid.

```js
ServerEvents.recipes(event => {
  event.custom({
    type: 'solarpunk:crystallizing',
    input_a: { id: 'minecraft:lava', amount: 250 },
    input_b: { id: 'minecraft:water', amount: 250 },   // optional
    result: { id: 'minecraft:obsidian', count: 1 },
    byproduct: { id: 'solarpunk:steam', amount: 50 },  // optional
    processing_time: 100                               // ticks
  }).id('kubejs:crystallizing/obsidian')
})
```

Inputs are plain fluids, not fluid tags.

### Particle Accelerator

Up to 9 ingredients, each with a count, make one item.

```js
ServerEvents.recipes(event => {
  event.custom({
    type: 'solarpunk:particle_accelerator',
    ingredients: [
      { tag: 'c:dusts/lithium', count: 8 },
      { item: 'minecraft:diamond', count: 1 }
    ],
    result: { id: 'minecraft:nether_star', count: 1 },
    min_diameter: 9,        // smallest ring that can make it
    min_speed: 128,         // RPM, 1 to 256
    stress: 16384.0,        // SU at min speed on a ring of exactly min_diameter (bigger rings draw more)
    processing_time: 400    // ticks
  }).id('kubejs:particle_accelerator/nether_star')
})
```

### Removing Recipes

```js
ServerEvents.recipes(event => {
  event.remove({ id: 'solarpunk:solar_heating/cobblestone_to_lava' })   // one recipe
  event.remove({ type: 'solarpunk:crystallizing' })                     // every Crystallizer recipe
})
```

Recipe IDs follow the recipe's file path in the mod, like `solarpunk:crystallizing/molten_salt_to_salt` or `solarpunk:particle_accelerator/diamond`. JEI shows a recipe's ID when advanced tooltips are on (F3+H).

## Datapacks

The same JSON works in a datapack, without the KubeJS wrapper. Save it as `data/<namespace>/recipe/<name>.json`:

```json
{
  "type": "solarpunk:solar_heating",
  "ingredient": { "item": "minecraft:netherrack" },
  "result": { "id": "minecraft:lava", "amount": 250 }
}
```

To remove one of Solarpunk's recipes, put a file at the same path under `data/solarpunk/recipe/` containing `{ "neoforge:conditions": [ { "type": "neoforge:false" } ] }`.
