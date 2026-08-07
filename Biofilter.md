# Biofilter

The Biofilter is a brass-tier machine that actively scrubs pollution from the chunks around it, reversing [[Global Warming]] decay over time. It only has an effect when the global warming system is enabled in the config.

## Crafting

| Recipe | Result |
|--------|--------|
| 4 Gravel (corners) + 3 Moss Block (edges) + 1 Brass Casing (center) + 1 Shaft (bottom center) | 1 Biofilter |

## Usage

Connect rotational power to the Biofilter's shaft. While powered and Global Warming is enabled, it draws stress from the kinetic network and removes pollution from every chunk within its radius once per second.

| Stat | Value |
|------|-------|
| Stress consumption | 256 SU while running |
| Absorption rate | 10 pollution/second per chunk in range |
| Radius | 32 blocks |

Both the absorption rate and radius are configurable (`biofilter_absorption_per_second`, `biofilter_radius_blocks`).

## Goggle Overlay

Wearing goggles and looking at a Biofilter shows the current pollution level of its chunk and how fast the filter is removing it.

## Effect

As pollution in a chunk drops, decayed blocks gradually heal back toward their original state, and once a chunk falls back below the decay threshold its biome restores to what it was before. See [[Global Warming]] for the full decay/healing cycle.
