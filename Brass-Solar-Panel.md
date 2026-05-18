# Brass Solar Panel

The Brass Solar Panel generates **Forge Energy (FE)** from sunlight and automatically exports it to adjacent FE-compatible machines.

## Requirements

- Clear sky above the block
- Daytime, no thunder

## Output

| Time of Day | FE/tick |
|-------------|---------|
| Morning / Evening | 40 FE/t |
| Noon (clear) | 80 FE/t |
| Noon (raining) | 40 FE/t |
| Night / Thunder | 0 FE/t |

- Internal buffer: **100,000 FE**
- Max export per face: **80 FE/t**
- Exports automatically to any touching FE storage or machine

## Goggle Readout

Wearing Create engineer's goggles while looking at the panel shows the current generation rate and total stored energy.

## Sound

The panel plays a soft electrical hum while generating power.