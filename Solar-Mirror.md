# Solar Mirror

The Solar Mirror is a freestanding heliostat that reflects sunlight toward a [[Solar Power Tower]]. Unlike most machines, it isn't attached to anything - it links to a nearby tower automatically once it can see it.

## Placement

Solar Mirrors can only be placed on the floor (right-click the top face of a block). The mirror's post and reflective plate poke up into the cell above it, so:

- There must be a free block of space directly above wherever you place it
- Once placed, that space above is reserved - nothing else can be built there while the mirror stands
- Breaking either half of the mirror removes the whole thing

## Linking

A tower automatically scans for mirrors every 2 seconds within a circular radius around itself (see [[Solar Power Tower]] for how that radius scales with height). A mirror links to the first tower that finds it and satisfies both:

- **Open sky** directly above the mirror
- **A clear line of sight** to the tower - other blocks in the way (terrain, walls, other structures) block the link

A mirror can only be linked to one tower at a time. If a linked mirror loses sky access or line of sight (something gets built in the way), it unlinks and becomes available again.

## Sun Tracking

Once linked, a mirror continuously reorients itself like a real dual-axis heliostat:

- The **post** yaws to face the tower
- The **plate** tilts to bisect the angle between the sun and the tower

This happens automatically, all day, with no input from the player - the mirror just needs to stay linked.

## Wrench Behaviour

Sneak + right-click with a Create wrench to break the mirror and drop it as an item.

## Notes

- Mirrors are purely passive otherwise - no fuel, no inventory, no player interaction beyond placing and breaking them.
- The old behavior of placing mirrors directly against a tower's walls no longer exists - mirrors are always freestanding now.
