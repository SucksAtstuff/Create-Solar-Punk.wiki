# Wires

Wires carry **Forge Energy (FE)** from block to block. Put a **Wire Connector** on each block, then string wire between them with a spool.

![Iron, Gold and Copper Wire between Wire Connectors](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/wires_and_connectors.png)

## Crafting

| Item | Recipe |
|------|--------|
| Wire Connector | Brass Nugget above a Brass Sheet, makes 4 |
| Copper Wire | Cut a Copper Sheet with a Mechanical Saw, makes 2 |
| Iron Wire | Cut an Iron Sheet with a Mechanical Saw, makes 2 |
| Gold Wire | Cut a Golden Sheet with a Mechanical Saw, makes 3 |
| Empty Spool | Planks, Stick, Planks in a column, makes 2 |
| Copper, Iron or Gold Spool | 4 matching Wires around an Empty Spool |

![Wire Connector recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/wire_connector.png) ![Empty Spool recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/empty_spool.png)

![Copper Wire recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/copper_wire.png) ![Iron Wire recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/iron_wire.png) ![Gold Wire recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/gold_wire.png)

![Copper Spool recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/copper_spool.png) ![Iron Spool recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/iron_spool.png) ![Gold Spool recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/gold_spool.png)

Wires use the common `c:wires` tags, so wires from other mods (like Succ's Essentials Extended) work too.

## Stringing a Wire

1. Place a **Wire Connector** on any face of any block. It needs something to sit on.
2. Right-click a connector with a **spool**. The spool glows to show the wire is started.
3. Right-click a second connector to finish the wire.

Sneak-click anything that isn't a connector, or click the first connector again, to cancel.

A spool holds **4 wires**, and each wire covers **8 blocks** of length. A 10-block wire uses 2. When a spool runs out, you get the Empty Spool back.

Each connector holds up to **8 wires**.

## Wire Types

| Wire | Max power | Max length |
|------|-----------|------------|
| Iron | 256 FE/t | 16 blocks |
| Copper | 1,024 FE/t | 24 blocks |
| Gold | 4,096 FE/t | 32 blocks |

## How Power Flows

Power that goes **into** a connector comes **out** into the blocks under every other connector in its network. A network is every connector you can reach by following wires.

- Generators that push power out ([[Brass Solar Panel]], [[Solar Glass|Solar Glass and Shingles]] and most other mods' generators) push it straight into a connector on them.
- Generators that **don't** push power out on their own get drained by the connector.
- Machines under the other connectors (a [[Streetlamp|Lights]], a [[Grow Lamp]], a battery from another mod) get the power.

Each wire carries at most its max power per tick, **shared** by everything going through it. A thin Iron wire in the middle of a network slows down everything past it.

Connectors don't store anything. Goggles show how many wires a connector has and how much power is going through it.

Power only gets through connectors in **loaded chunks**.

## Wire Switch and Redstone Wire Relay

A **Wire Switch** is a knife switch with two wire posts. Use it to cut power to a street of lights, a greenhouse or a whole wing of your base.

![Streetlamps on a wire with a closed Wire Switch](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/wire_switch_on.png)

![The same Streetlamps with the Wire Switch open](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/wire_switch_off.png)

| Item | Recipe |
|------|--------|
| Wire Switch | Andesite Casing, Lever and 2 Wire Connectors, shapeless |
| Redstone Wire Relay | Wire Switch and an Electron Tube, shapeless |

![Wire Switch recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/wire_switch.png) ![Redstone Wire Relay recipe](https://raw.githubusercontent.com/SucksAtstuff/Create-Solar-Punk/master/docs/photos/recipes/redstone_wire_relay.png)

- Place it on any face of a block, like a Lever.
- String wires to each **post**: the spool picks the post nearest where you click.
- While it's **closed**, power passes from the wires on one post to the wires on the other. Right-click to flip it **open** and the network splits in two.

The **Redstone Wire Relay** is a Wire Switch thrown by redstone: it's closed while powered. Hit it with a Wrench to invert it, so it's open while powered. Pair it with a Daylight Sensor or a solar panel's Comparator signal.

A Comparator reads 15 from either one while it's closed.

## Removing Wires

- **Shears** on a connector cut every wire on it and drop the wires.
- **Breaking** a connector drops its wires too.

You always get back exactly the wires the connection used.

## Config

Under `machines.wires`: the power and length of each wire type, `blocks_per_wire` and `max_connections`.
