# Solar Mirror

The Solar Mirror (also called a heliostat) is a passive reflector block that directs sunlight toward a [[Solar Power Tower]]. Mirrors have no inventory or logic of their own — the tower counts them and adjusts its output accordingly.

## Placement

Right-click any surface to place a Solar Mirror with its base flush against that surface:

- **Floor** (click the top face of a block): mirror stands upright on the ground
- **Wall** (click the side face of a block): mirror mounts flush against the wall, base against the surface
- **Ceiling** (click the bottom face of a block): mirror hangs upside-down from the ceiling

## Counting Rules

A mirror only counts toward a tower's efficiency if it is placed **directly touching** one of the four side faces of the tower. Mirrors stacked outward away from the tower (touching another mirror instead of the tower) do **not** count.

Each row-column slot on the tower wall accepts exactly one mirror.

## Wrench Behaviour

Right-click with a Create wrench to cycle the mirror through all six facing directions in order:

**UP → NORTH → EAST → SOUTH → WEST → DOWN → UP …**

This lets you reorient a placed mirror without breaking and re-placing it.

Sneak + right-click breaks the mirror and drops it as an item.

## Notes

- The mirror glass is translucent.
- Mirrors do not need a direct line of sight to the sky — the tower's own sunlight check covers that.
- Mirrors are purely passive; they have no block entity and do not tick.