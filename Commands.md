<p align="center">
<img src="./logo.png" alt="pack_icon" width="150"/>
</p>

**Table of Contents:**
- [Help](#help)
- [InfoDisplay Feature Setting](#infodisplay-feature-setting)
- [Global Feature Setting](#global-feature-setting)
- [Camera](#camera)
- [Hopper Counters](#hopper-counters)
- [Game Information](#game-information)
  - [Health](#health)
  - [Entity Density](#entity-density)
  - [Distance](#distance)
  - [Data](#data)
- [TNT](#tnt)
  - [TNT Log](#tnt-log)
  - [Summon TNT](#summon-tnt)
- [Warps](#warps)
- [Quality of Life](#quality-of-life)
  - [Peek](#peek)
  - [Jump](#jump)
  - [Gamemode](#gamemode)
- [Debug](#debug)
  - [Reset All](#reset-all)

---

## Help

**Usage: `./help`**  
Displays every command's usage and a short description. Additionally, it shows the current values of Global Features and InfoDisplay Features.

## InfoDisplay Feature Setting

Manages which InfoDisplay features are enabled for you. These are per-player features and do not affect other players.

**Usage: `./info <feature> <true|false>`**  
Enables/disables an InfoDisplay feature. Alias: **`./i <feature> <true|false>`**

## Global Feature Setting

Manages which global features are enabled. These are global features that affect all players and can be toggled by any player. This is meant to be accessible by OPs only, but due to https://bugs.mojang.com/browse/BDS-18725, this is not currently possible.

**Usage: `./feature <feature> <true|false>`**  
Enables/disables a Global Feature. 

## Camera

Allows you to set up a tripod to view your work on-demand.

**Usage: `./camera place`**
Places down a camera for you to return to later. Alias: **`./cp`**

**Usage: `./camera view`**  
Toggles viewing your placed camera. Your player will still be able to move around and interact as normal while viewing your placed camera. Alias: **`./cv`**

## Hopper Counters

Hopper Counters are a great way to count items and test farm rates. There are 16 channels, each named after a Minecraft wool color (red, cyan, light_blue, etc.). To get set up with a hopper counter, just place a hopper that faces into a wool block. When you place down your first hopper counter, a timer which is used to calculate item rates starts. While you use them, remember that items that go in *don't come out*.

**Usage: `./counter`**  
Displays information about the item counts in each channel. This includes metrics like the total items and items per hour, and the same divided up into individual item types. Alias: **`./ct`**

**Usage: `./counter <color|all>`**  
Does the same as `./counter`, but displays info for only one channel. Using the `all` keyword has exactly the same behavior as `./counter`. Alias: **`./ct <color>`**

**Usage: `./counter reset`**  
Resets the count of all channels to zero and restarts the timer. Alias: **`./ct <reset>`**

**Usage: `./counter realtime`**
Toggles between using real-world time and Minecraft tick-based time to do rate calculations. This will also reset all counters. NOTE: This value is not saved between restarts. Alias: **`./ct realtime`**

**In the InfoDisplay**  
Hopper Counters can be viewed in the InfoDisplay in real-time. By enabling the `hopperCounters` feature in the InfoDisplay, all active hopper counter channels will show up in your InfoDisplay. Additionally, you can change whether each channel is set to display how many items its receiving per hour, minute, or second instead of the normal count using the command below.

**Usage: `./counter <color|all> <mode>`**  
Changes the mode of a channel while tracking hopper counters in the InfoDisplay. `countmode` displays a count of every item that passes through. `perhourmode`, `perminutemode`, `persecondmode` displays the number of items per hour, minute, and second respectively. Alias: **`./ct <color> <mode>`**

## Game Information

### Health
**Usage: `./health`**  
Displays the server's current ticks per second (TPS) and milliseconds per tick (MSPT). Additionally, it also displays the entity count for each dimension.

### Entity Density
**Usage: `./entityDensity <dimension> <grid size>`**  
Identifies dense areas of entities in the specified dimension and displays the entity count for each dimension. Valid dimension names include `overworld`, `nether`, `end`, `the_end`, `o`, `n`, and, `e`. Recommended grid sizes: 100-512 or more.

### Distance
Calculates the cartesian, manhattan, and spherical distances between two points.

**Usage: `./distance target`**  
Calculates the distance in blocks between your head and the block or entity you are looking at down to three decimal places. Note that entity positions are at their foot. Alias: **`./d target`**

**Usage: `./distance from <x y z> to [x y z]`**  
Calculates the distance in blocks between the two points. The `to` coordinates can be omitted to use your player's position. Alias: **`./d from <x y z> to [x y z]`**

**Usage: `./distance from [x y z]`**  
Saves a location to calculate distance to later. The coordinates can be omitted to use your player's position. Alias: **`./d from [x y z]`**

**Usage: `./distance to [x y z]`**
Calculates the distance in blocks between the saved location and the specified coordinates. The coordinates can be omitted to use your player's position. Alias: **`./d to [x y z]`**

### Data
**Usage: `./data`**
Displays information about the block you are looking at. This includes the block's name, location, dimension, properties, states, components, and tags.

## TNT

### TNT Log
**Usage: `./tntlog <on|off>`**  
Logs the location of all primed TNT entities in chat. This command is per-player and will not affect other players.

**Usage: `./tntlog <precision>`**  
Sets the number of decimal places to truncate the tnt location at. There is a maximum of 15 and a minimum of 0 and the default is 2. This command is per-player and will not affect other players.

### Summon TNT
**Usage: `./summontnt <amount>`**  
Summons the specified amount of primed TNT at your location. Only usable while in Creative mode.

## Warps

Warps are simple teleport locations that can be set by any player. They are global, so any player can teleport to a warp once it has been created. These commands are particularly useful in a CMP (Creative MultiPlayer) setting. Warps cannot be added, removed, or teleported to while in survival mode unless the `warpInSurvival` feature is enabled.

**Usage: `./warp <add|remove> <name>`**  
Adds or removes a warp. Alias: **`./w <add|remove> <name>`**

**Usage: `./warp <name>`**  
Teleports you to a warp. Alias: **`./w <name>`**

**Usage: `./warps`**  
Lists all available warps in chat.

## Quality of Life

### Peek
**Usage: `./peek`**  
Show the inventory in chat of the block or entity you're looking at up to 64 chunks away. Alias: **`./p`**

### Jump
**Usage: `./jump`**  
Teleports you to the block you are currently looking at with a maximum range of 64 chunks. Jumping is disabled in Survival mode unless the `jumpInSurvival` feature is enabled. Alias: **`./j`**

### Gamemode
**Usage: `./c`, `./s`, and `./sp`**  
Can be used to quickly switch between creative (`c`), survival (`s`), and spectator (`sp`) mode. The player must have the required permissions to do so.

## Debug

### Reset All
**Usage: `./resetall`**  
Resets all InfoDisplay features and data. This command is useful when the InfoDisplay is not working correctly, especially after updating the pack.