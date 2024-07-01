This is the commands page explaining the commands in the Amelix InfoDisplay. Here, all commands are listed and their functions are described.

# Commands

**Table Of Contents:**
- [Help](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#help)
- [InfoDisplay Feature Setting](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#infodisplay-feature-setting)
- [Global Feature Setting](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#global-feature-setting)
- [Camera](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#camera)
- [Hopper Counters](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#hopper-counters)
- [Lag Diagnosing](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#lag-diagnosing)
- [TNT](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#tnt)
- [Warps](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#warps)
- [Quality of Life](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#quality-of-life)
- [Debug](https://github.com/ForestOfLight/AmelixInfoDisplay/wiki/_new?wiki%5Bname%5D=_Sidebar#debug)

---

## Help

**Usage: `./help`**  
Displays every command's usage and a short description. Additionally, it shows the current values of Global Features and InfoDisplay Features.

## InfoDisplay Feature Setting

Manages which InfoDisplay features are enabled for you. These are per-player features and do not affect other players.

**Usage: `./info <feature> <true|false>`**  
Enables/disables an InfoDisplay feature. Alias: **`./i`**

## Global Feature Setting

Manages which global features are enabled. These are global features that affect all players and can be toggled by any player. This is meant to be accessible by OPs only, but due to https://bugs.mojang.com/browse/BDS-18725, this is not currently possible.

**Usage: `./feature <feature> <true|false>`**  
Enables/disables a Global Feature. 

## Camera

Allows you to set up a sort of tripod to view your work.

**Usage: `./placecamera`**  
Places down a camera for you to return to later. Alias: **`./pc`**

**Usage: `./viewcamera`**  
Toggles viewing your placed camera. Your player will still be able to move around and interact as normal while viewing your placed camera. Alias: **`./vc`**

## Hopper Counters

Hopper Counters are a great way to count items. There are 16 channels, each named after a Minecraft dye color (red, cyan, light_blue, etc.). These commands are particularly useful in a Creative world setting. To get set up with a hopper counter, look at a hopper and add it to a channel. Then, making sure showDisplay and hopperCounters are enabled in the InfoDisplay, you can track the count of that channel in the InfoDisplay using the counter track command. Then you should be able to watch the counter tick up, no-problem! Additionally, you can set it to display how many items its receiving per hour, minute, or second instead of the normal count.

While you use them, remember that items that go in *don't come out*.

**Usage: `./counter <color> <add|remove>`**  
Adds or removes the hopper you are looking at to or from a channel. You can add multiple hoppers to a single channel. Using remove while not looking at a hopper will remove all hoppers in that channel. Another way to remove a single hopper is just to break it in the world. Alias: **`./ct`**

**Usage: `./counter <color|all> <track|untrack>`**  
Tracks or untracks a channel (or all channels) in the InfoDisplay. Alias: **`./ct`**

**Usage: `./counter <color|all> <reset>`**  
Resets the count of a channel (or all channels) to zero. Alias: **`./ct`**

**Usage: `./counter <color> <query>`**  
Displays the count of a channel in chat. Alias: **`./ct`**

**Usage: `./counter <color> <mode>`**  
Changes the mode of the channel. `countmode` counts every item that passes through. `hourmode`, `minutemode`, `secondmode` displays the number of items per hour, minute, and second respectively. The mode can be changed at any time without resetting the channel. Alias: **`./ct`**

**Usage: `./counters`**  
Lists all available hopper counters, their counts, and their hourly rate. Alias: **`./cts`**

## Lag Diagnosing

**Usage: `./health`**  
Displays the server's current ticks per second (TPS) and milliseconds per tick (MSPT) in chat.

**Usage: `./entityDensity <dimension> <grid size>`**  
Identifies dense areas of entities in the specified dimension. Recommended grid sizes: 100-512 or more.

## TNT

**Usage: `./tntlog <on|off>`**  
Logs the location of all primed TNT entities in chat. This command is per-player and will not affect other players.

**Usage: `./tntlog <precision>`**  
Sets the number of decimal places to truncate the tnt location at. The default is 2. Please include quotes around the number field (ex. `./tntlog `6`). There is a maximum of 15 and a minimum of 0. This command is per-player and will not affect other players.

**Usage: `./summontnt <amount>`**  
Summons the specified amount of primed TNT at your location. Only usable while in Creative mode.

## Warps

Warps are simple teleport locations that can be set by any player. They are global, so any player can teleport to a warp once it has been created. These commands are particularly useful in a CMP (Creative MultiPlayer) setting. Warps cannot be set or used while in survival mode unless the `warpInSurvival` feature is enabled.

**Usage: `./warp <add|remove> <name>`**  
Adds or removes a warp. Any name that is not a single-word string should be encased in quotes. Alias: **`./w`**

**Usage: `./warp tp <name>`**  
Teleports you to a warp. The warp name should still be encased in quotes if it is not a single-word string. Alias: **`./w`**

**Usage: `./warps`**  
Lists all available warps in chat.

## Quality of Life

**Usage: `./peek`**  
Show the inventory in chat of the block or entity you're looking at up to 64 chunks away. Alias: **`./p`**

**Usage: `./jump`**  
Teleports you to the block you are currently looking at with a maximum range of 64 chunks. Jumping is disabled in Survival mode unless the `jumpInSurvival` feature is enabled. Alias: **`./j`**

**Usage: `./c`, `./s`, and `./sp`**  
Can be used to quickly switch between creative (`c`), survival (`s`), and spectator (`sp`) mode. The player must have the required permissions to do so.

**Usage: `./distance`**  
Calculates the distance in blocks between you and the block or entity you are looking at down to three decimal places. Note that entity positions are at their foot, and block position is non-exact (no decimal places). Alias: **`./d`**

## Debug

**Usage: `./resetall`**  
Resets all InfoDisplay features and data. This command is useful when the InfoDisplay is not working correctly, especially after updating the pack.