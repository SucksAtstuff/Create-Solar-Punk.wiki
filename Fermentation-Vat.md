# Fermentation Vat

The Fermentation Vat converts Biomass and water into **Biofuel** over time. It is a multiblock structure that can be stacked vertically to increase tank capacity.

## Multiblock

Stack multiple Fermentation Vat blocks vertically (up to 16 high, in a 1x1, 2x2, or 3x3 footprint) to form a larger vat. All blocks in the column act as a single unit with a shared tank. If you hold a full layer's worth of vat blocks in your inventory, placing onto an existing vat places the entire layer at once.

| Stat | Value per block |
|------|-----------------|
| Water tank | 8,000 mB |
| Biofuel tank | 8,000 mB |

A 3x3x4 vat (36 blocks) holds 288,000 mB of water and 288,000 mB of biofuel.

## Fermentation Process

Each batch consumes:
- 1 Biomass (any item in the `c:bio_fuels` tag)
- 1,000 mB water

And produces:
- 1,000 mB Biofuel after **400 ticks (20 seconds)**

Fermentation runs continuously as long as biomass and water are available and the biofuel tank has space.

## Fluid I/O

Pipe water in and biofuel out through any face. A hopper or Create funnel can insert biomass into the input slot.

## Goggle Readout

Wearing Create engineer's goggles while looking at the vat shows water level, biofuel level, and fermentation progress.