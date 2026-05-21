# Solar Power Tower

The Solar Power Tower is a large multiblock structure that concentrates reflected sunlight to produce [[Molten Salt|Salt]] at scale. It is the high-throughput successor to the [[Solar Heater]] and rewards careful placement of [[Solar Mirror|Solar Mirror]].

## Building the Tower

Place Solar Power Tower blocks in a square footprint (1×1, 2×2, or 3×3) and stack them vertically. Use the **Solar Power Tower item** while looking at the side of an existing tower block to auto-fill an entire vertical column in one click, the same way fluid tanks and the Fermentation Vat work.

| Footprint | Max height |
|-----------|-----------|
| 1×1       | 5 blocks  |
| 2×2       | 10 blocks |
| 3×3       | 20 blocks |

> **Minimum size:** the tower requires at least a **3×3 footprint** to produce anything. Smaller towers are structurally valid but inactive.

## Requirements

- Clear sky above the **top block** of the tower
- Daytime (before 12,000 ticks)
- No rain or thunderstorm
- Water supply piped into any face
- [[Solar Mirror|Solar Mirrors]] placed against the tower's side faces

## Solar Mirrors

[[Solar Mirror|Solar Mirrors]] must be placed **directly touching** one of the four side faces of the tower - no stacking mirrors outward away from the tower. Each adjacent mirror slot on the tower wall can hold one mirror.

The tower counts mirrors every 2 seconds. Only mirrors with a clear line of sight to the sky are not required - any mirror touching the wall counts.

### Efficiency Curve

Mirror efficiency follows a **triangle curve**:

- **0 mirrors → 0% efficiency**
- **Optimal count → 100% efficiency**
- **2× optimal → 0% efficiency** (over-mirroring shuts production down)

| Footprint | Optimal mirrors | Maximum mirrors |
|-----------|-----------------|-----------------|
| 1×1 (h=5) | 10              | 20              |
| 2×2 (h=10)| 40              | 80              |
| 3×3 (h=20)| 120             | 240             |

Optimal mirror count = **2 × width × height** (filling half the available wall faces).

## Production

The tower converts water into Molten Salt. Production rate scales with footprint area and tower height:

```
rate (mB/tick) = width² × (height / maxHeight)^1.5 × mirrorEfficiency
```

At full size and 100% mirror efficiency:

| Footprint | Height | Salt out  | Water in   |
|-----------|--------|-----------|------------|
| 3×3       | 20     | 9 mB/tick | 81 mB/tick |
| 2×2       | 10     | 4 mB/tick | 16 mB/tick |
| 1×1       | 5      | 1 mB/tick | 1 mB/tick  |

Water consumption scales with **width²** - a 3×3 tower uses 9 mB of water per mB of salt produced. Plan your water infrastructure accordingly.

## Fluid I/O

Water fills in through any face. Molten Salt drains from any face. Both tanks scale with total block count (8,000 mB per block).

## Visual Feedback

The tower's side displays a **water gauge** (needle driven by water tank fill level). The block texture changes between inactive, active (sun only), and active-with-mirrors states.

## Wrench Behaviour

Sneak + right-click with a Create wrench to break the tower and collect all blocks. Right-clicking without sneaking does nothing (the tower is symmetric).