# Biofilter

The Biofilter uses **rotational force** to scrub pollution out of the chunks around it, undoing [[Global Warming]] damage over time. It only does something when Global Warming is turned on.

## Crafting

![Biofilter recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/biofilter.png)

## Using It

Connect a shaft to its **bottom**. While it spins, it removes pollution from **every chunk within 32 blocks**, once a second.

The faster it spins, the faster it cleans, and the more stress it uses:

| Speed | Pollution removed per second (each chunk) | Stress used |
|-------|-------------------------------------------|-------------|
| 16 RPM | 10 | 4,096 SU |
| 64 RPM | 40 | 16,384 SU |
| 256 RPM | 160 | 65,536 SU |

Several Biofilters stack: each one cleans on its own.

## Carbon Dust

The Biofilter collects **Carbon Dust** from the pollution it removes. Take it out by hand or with a funnel, and compact 4 of it into [[Biochar]] in a Mechanical Press over a Basin. It also mixes with Salt into Gunpowder.

## Info

- Goggles show the pollution level of its chunk and how fast it's cleaning.
- A Comparator reads 0 in clean air, rising with its chunk's pollution up to 15 at the biome decay threshold.
- As a [[Display Link|Display Links]] source it shows **Chunk Pollution** and **Pollution Level** (as a % of the decay threshold).
- It makes a sound while running.

The cleaning rate and range can be changed in the config (`biofilter_absorption_per_rpm`, `biofilter_radius_blocks`).
