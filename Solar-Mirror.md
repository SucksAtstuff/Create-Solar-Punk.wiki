# Solar Mirror

The Solar Mirror is a sun-tracking mirror (a heliostat) that reflects sunlight onto a [[Solar Power Tower]]. A tower doesn't produce anything without them.

## Crafting

Made by **sequenced assembly**, starting from an Iron Sheet:

1. Deploy a Glass Pane
2. Deploy a Cogwheel
3. Press

![Solar Mirror sequenced assembly](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/solar_mirror.png)

## Placing

- Mirrors go **on the ground**: place them on the top of a block.
- A mirror is **two blocks tall**: its post and mirror stick up into the block above, so that space has to be free.
- Breaking either half breaks the whole mirror. Sneak-right-click it with a Wrench to pick it up.

## Linking

You don't connect mirrors by hand. Every 2 seconds, each tower looks for mirrors within its search radius (see [[Solar Power Tower]]). A mirror links to a tower when it has:

- **open sky** above it, and
- a **clear line of sight** to the tower. Terrain, walls or other buildings in between block it.

A mirror links to one tower at a time. If something later blocks its sky or its view of the tower, it unlinks and can link to another tower.

## Tracking the Sun

Once linked, a mirror moves on its own all day:

- the **post** turns to face the tower, and
- the **mirror** tilts to bounce the sun toward it.

## Tips

- Spread mirrors out in rings around the tower so they don't block each other's view.
- Don't add more mirrors than the tower's ideal number: past that, efficiency goes back down. The [[Solar Power Tower]] page has the numbers, and goggles on the tower show its current efficiency.
