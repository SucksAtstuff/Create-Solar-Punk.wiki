# Fermentation Vat

The Fermentation Vat converts Biomass and water into **Biofuel**. It is a multiblock structure that can be stacked vertically to increase tank capacity.

## Multiblock

Stack vat blocks vertically (up to 16 high, in a 1x1, 2x2, or 3x3 footprint). All blocks act as a single unit with a shared tank. If you hold enough vat blocks in your inventory, placing onto an existing vat places the entire layer at once.

> **Minimum size:** the vat requires at least a **2×2 footprint** and **4 blocks of height** to ferment anything. Smaller vats are structurally valid but inactive. Goggles show the current batch scale and warn when the vat is too small to function.

| Stat | Value per block |
|------|-----------------|
| Water tank | 8,000 mB |
| Biofuel tank | 8,000 mB |

## Fermentation Process

Each footprint block consumes 1 Biomass and 1,000 mB of water per batch, producing 1,000 mB of Biofuel, over **400 ticks (20 seconds)**. Batch size scales with footprint area - a 2×2 vat processes 4 batches worth of inputs/outputs per cycle, a 3×3 processes 9. Height only adds tank capacity, not batch size, so a wider vat is more productive than a taller one of the same footprint.

Pipe water in and biofuel out through any face. Insert biomass via hopper or Create funnel.