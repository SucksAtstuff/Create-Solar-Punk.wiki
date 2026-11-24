# Compatibility

None of these mods are required. Each feature turns on by itself when the other mod is installed.

## JEI

Adds recipe pages for the [[Solar Heater]], [[Fermentation Vat]], [[Bioreactor]], [[Solar Power Tower]], [[Crystallizer]], [[Particle Accelerator]], [[Electrolyzer]] and [[Fuel Cell]]. Create's own recipe types (crushing, mixing, sequenced assembly and so on) show Solarpunk's recipes as usual.

## Create: Cosmonautics (Solar Power in Space)

Solar blocks work in space: the [[Andesite Solar Panel]], [[Brass Solar Panel]], [[Solar Heater]] and [[Solar Power Tower]].

**Deep space**
- Solar blocks follow where the sun **really is**. Turn your station away from it and they go dark.
- Fly into a planet's shadow and it's night.
- Your station's own hull can shade them.
- Stations are built as ships with Create: Aeronautics, and panels turn with the ship, so "up" is always the ship's up.
- There's no weather in space.

**The Moon**
- Solar blocks follow the Moon's own day and night, not the Overworld's, and never get rained on.

Goggles show the panel's real output wherever it is.

**Config** (under `generators.space`):
- `output_multiplier` boosts solar output in deep space.
- `real_sun = false` makes deep space always sunny instead, so panels only need a clear view straight up.

Built against Cosmonautics 26.08.307. This feature reads Cosmonautics' internals, so a future Cosmonautics update could break it; if it does, deep space simply becomes always sunny.

**Rockets**
- Cosmonautics rocket thrusters burn Solarpunk **Hydrogen** as fuel and take Solarpunk **Oxygen** as oxidizer, so an [[Electrolyzer]] can fuel a rocket from sunlight.

### Other Space Mods

Modpacks can make any dimension work the same way by adding its dimension type to one of these tags with a datapack:

| Tag | Effect |
|-----|--------|
| `solarpunk:always_sunny` | Constant sunshine, no weather |
| `solarpunk:no_weather` | Normal day and night, but no rain |

## Create: New Age

The [[Heat Battery]] connects to New Age's heat pipes and machines. Its temperature follows its charge:

- a charged battery **heats** them (a full one can run a Superheated New Age Heater for a few minutes);
- an emptier battery **soaks up** their heat.

Their heat and its charge trade evenly, so heat can't be duplicated. Config: `new_age_max_temperature` and `new_age_heat_rate` under `machines.heat_battery`.

New Age's Generator Coil is also excluded from [[Global Warming]] pollution.

## Create: Northstar Redux

- The [[Steam Turbine]] can burn Northstar's **Liquid Hydrogen** instead of Steam, at the same rate. Pipe it in the same way; let the tank run dry before switching between the two.
- Northstar's Salt works in Solarpunk recipes, and Solarpunk's Salt works in Northstar's.
- [[Fuel Cell]]s burn Northstar's Liquid Hydrogen as well as Solarpunk Hydrogen.
- Turn on `northstar_hydrogen` under `machines.electrolyzer` and the [[Electrolyzer]] makes Liquid Hydrogen instead, for Northstar's rockets or the Steam Turbine.
- Solarpunk **Oxygen** is breathable: Northstar's Oxygen Sealer and Oxygen Filler take it, so a [[Bioreactor]] can keep a space base's air going.

## Create: CROWNS

The [[Steam Turbine]] burns steam from CROWNS boilers and reactors: pipe it straight in. It only takes steam that's at least 90% boiled (wetter steam is refused; `crowns_min_vapor_quality` under `generators.steam_turbine`). It works one way only: CROWNS machines don't take Solarpunk Steam.

## Create: Food

Create: Food's Salt works in Solarpunk recipes, and Solarpunk's Salt works in Create: Food's.

## Serene Seasons

Solar output changes with the season, for the Solar Panels and the Solar Power Tower:

- highest at midsummer (115% by default),
- lowest at midwinter (70% by default),
- close to normal in spring and autumn.

Hot biomes (desert, savanna, badlands, jungle) barely change, since Serene Seasons treats them as having no seasons. Only the Overworld is affected.

Config (under `generators.serene_seasons`): `enabled`, `summer_multiplier`, `winter_multiplier`.

Crops under greenhouse glass and Solar Glass grow in **every season** (see [[Greenhouse]]).

## Create: Diesel Generators

With [[Global Warming]] on, the Diesel, Large Diesel and Huge Diesel Engines pollute.

## Create: Aeronautics

- Solar blocks on contraptions follow the **real sun angle**: tilt the contraption toward the sun for full output, or away from it for less (down to the dawn output, never zero while the sun is up), so sun-tracking solar arrays work. [[Solar Shingles|Solar Glass and Shingles]] also make more on a roof sloping toward the sun. Turn both off with `generators.sun_angle` in the config. The [[Sun Offset|Display Links]] readout helps line them up.
- They're shaded by the world around them, so flying one indoors or underground stops it working.
- Contraptions cast shade: parking one over solar blocks, on the ground or on another contraption, blocks their sunlight.
- With [[Global Warming]] on, Portable Engines pollute, including on moving airships, where they pollute the real chunks under the ship.

## Materials From Other Mods

Recipes accept the common versions of materials from any mod: salt, lithium, beryllium, metal ingots and nuggets, Create's sheets, and glass. The [[Fusion Reactor]] accepts Lithium Dust from other mods.
