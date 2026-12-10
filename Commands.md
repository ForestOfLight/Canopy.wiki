<p align="center">
<img src="./logo.png" alt="pack_icon" width="150"/>
</p>

**Table of Contents:**
- [Help](#help)
- [Global Rule Setting](#global-rule-setting)
- [InfoDisplay Rule Setting](#infodisplay-rule-setting)
- [Game Information](#game-information)
  - [Data](#data)
  - [Debug Entity](#debug-entity)
  - [Analyze Area](#analyze-area)
  - [Distance](#distance)
  - [Entity Density](#entity-density)
  - [Health](#health)
  - [Log](#log)
  - [Peek](#peek)
  - [Position](#position)
  - [Track Events](#track-events)
  - [Biome Edges](#biome-edges)
  - [Simulation Map](#simulation-map)
  - [Hardcoded Spawn Spots](#hardcoded-spawn-spots)
- [Tick](#tick)
- [Simulated Player Control](#simulated-player-control)
- [Hopper Counters](#hopper-counters)
- [Hopper Generators](#hopper-generators)
- [Spawn Tracking](#spawn-tracking)
- [Lifetime Tracking](#lifetime-tracking)
- [Warps](#warps)
- [Quality of Life](#quality-of-life)
  - [Butcher](#butcher)
  - [Camera](#camera)
  - [Claim Projectiles](#claim-projectiles)
  - [Cleanup](#cleanup)
  - [Dimensional Teleport](#dimensional-teleport)
  - [Gamemode](#gamemode)
  - [Jump](#jump)
  - [Loop](#loop)
  - [Quick Fill Mode](#quick-fill-mode)
  - [Re-Test](#re-test)
  - [Sit](#sit)
  - [Velocity](#velocity)

---

**Before Reading Onward:**

Some commands are prefixed with `./` and some are prefixed with `/`. 

- `/` commands are vanilla commands that support autocomplete and can (usually) be run in command blocks. 
- `./` commands are **Canopy**-specific commands that can be run in chat. 

**Canopy** is currently in the process of transitioning all `./` commands to `/` commands, so some commands may still use `./`. 

## Help

**Usage: `./help [page/searchTerm]`**  
Displays every command's and every rule's usage and a short description. Default page names include "InfoDisplay", "Rules", and several numbered pages of commands. There is also a page for any loaded extensions. Specifying a search term will display any command or rule that includes that term.

This only includes `./` commands. To see a list of `/` commands, use the vanilla `/help` command.

## Global Rule Setting

Manages which global rules are enabled. These are global rules that affect all players and can be toggled by opped players.

Enable, disable, or set the value of a rule, open the rules menu, or display the Canopy version.

**Usage: `/canopy <rule: CanopyRule> [value: String]`**  
Enable, disable, or set a rule's value. Omit the value to query the current setting. Numeric values must be wrapped in quotes (e.g. `"16"`), as the vanilla command parser will not accept an unquoted number for this argument. Requires OP.

**Usage: `/canopy menu`**  
Opens a form with a toggle or field for every rule. Requires OP.

**Usage: `/canopy version`**  
Displays the Canopy version and all loaded extensions. Requires OP.

## InfoDisplay Rule Setting

Manages which InfoDisplay rules are enabled for you. These are per-player rules and do not affect other players.

Lists, queries, or toggles InfoDisplay rules for yourself, or opens the InfoDisplay menu.

**Usage: `/info <rule: InfoDisplayRule> [value: Boolean]`**  
Display the current state and description of an InfoDisplay rule, or provide a value to enable or disable it.

**Usage: `/info menu`**  
Opens a form with a toggle for every InfoDisplay rule.

## Game Information
These commands will help you gather information about the world around you.

### Data

**Usage: `/data [entity: EntitySelector]`**  
Displays information about blocks or entities. If the entity argument is specified, it will display information about that entity. Otherwise, information about the block or entity you are looking at will be displayed. This includes the its name, location, dimension, properties, states, components, component data, tags, and other info.

### Debug Entity

**Usage: `/debugentity <entities: EntitySelector> <debugAction: add/remove> <debugableProperty: age/breath/container/effects/equipment/exhaustion/flyspeed/friction/growup/headlocation/health/horse/hunger/id/isclimbing/isfalling/isillagercaptain/isinwater/isonground/issleeping/issneaking/issprinting/isswimming/isvalid/item/lavamovement/leash/location/movement/nametag/onfire/projectile/pushthrough/ride/riding/rotation/saturation/scale/skinid/speed/tame/target/tnt/typeid/underwatermovement/families/variant/velocity/viewdirection/wantsjockey/attackbox/collisionbox/hitbox/eyelevel/viewdirectionvector>`**  
Overlays debug information on selected entities. Requires OP.

### Analyze Area

Analyze a region of blocks with a JavaScript expression (parsed by jsep). The expression is evaluated for each block in the region, and if it returns a truthy value, the block is considered a match. The expression has access all properties and methods that can be accessed in restricted-execution mode from a [block](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/block?view=minecraft-bedrock-experimental) object. The `block` source keyword can be included or not.

Example expressions:
- Stone block: `typeId == 'minecraft:stone'`
- Immovable block: `getComponent('minecraft:movable').movementType == 'Immovable'`
- Liquid source block: `permutation.getState('liquid_depth') == 0`- Unlocked hopper: `typeId == 'minecraft:hopper' && getRedstonePower() == 0`

**Usage: `/analyzearea `**  
Open the area analyses menu. Requires OP.

**Usage: `/analyzearea create [name: String]`**  
Open the create form, prefilled with the name if one is given. Requires OP.

**Usage: `/analyzearea create <name: String> <from: Location> <to: Location>`**  
Open the saved analysis for those coordinates, or a create form prefilled with that name and those coordinates. Requires OP.

**Usage: `/analyzearea create <name: String> <from: Location> <to: Location> <expression: String>`**  
Create and run an analysis with that name. Names must be unique. Requires OP.

**Usage: `/analyzearea remove <name: String>`**  
Remove the saved analysis with that name. Requires OP.

### Distance
Calculates the cartesian, flat cartesian, and manhattan distances between two points.

**Usage: `./distance target`**  
Calculates the distance in blocks between your head and the block or entity you are looking at down to three decimal places. Note that entity positions are at their foot. Alias: **`./d target`**

**Usage: `./distance from <x y z> to [x y z]`**  
Calculates the distance in blocks between the two points. The `to` coordinates can be omitted to use your player's position. Alias: **`./d from <x y z> to [x y z]`**

**Usage: `./distance from [x y z]`**  
Saves a location to calculate distance to later. The coordinates can be omitted to use your player's position. Alias: **`./d from [x y z]`**

**Usage: `./distance to [x y z]`**  
Calculates the distance in blocks between the saved location and the specified coordinates. The coordinates can be omitted to use your player's position. Alias: **`./d to [x y z]`**

### Entity Density

**Usage: `/entitydensity <gridSize: Integer> [dimension: enum]`**  
Displays the entity count for each dimension and identifies dense areas of entities in the specified dimension. The dimension argument can be omitted to use your current dimension. Recommended grid sizes: 100-512 or more.

### Health

**Usage: `/health`**  
Profiles the server's tick speed for five seconds, displaying the average ticks per second (TPS) and the milliseconds per tick (MSPT). Also shows the lowest and highest values of each over that time. Additionally, this command also displays the entity count for each dimension.

### Log

**Usage: `/log <logtype: projectiles/falling_blocks/tnt> [precision: Integer]`**  
Logs the location of the specified entity type in chat. The precision argument is optional and sets the number of decimal places to truncate the entity location at. There is a maximum of 15 and the default is 3.

### Peek

**Usage: `/peek [target: EntitySelector]`**  
Opens a mirrored container for the block or entity you are looking at, up to 96 blocks away, or for the entity you select. Changes you make are written back to the real container. Requires creative mode.

### Position

**Usage: `/pos [player: PlayerSelector]`**  
Displays your current position, or the position of another player. Shows dimension and relative nether/overworld position as well.

### Track Events

**Usage: `/trackevent <eventName: chatSend/playerPlaceBlock/playerBreakBlock/entityRemove/playerLeave/explosion/playerInteractWithBlock/playerInteractWithEntity/playerItemAttackEntity/entityHurt/itemUse/worldLoad/entitySpawn/entityContainerOpened/entityContainerClosed/entityDie/entityHitEntity/entityLoad/entityTamed/effectAdd/playerInventoryItemChange/pistonActivate/playerStartBreakingBlock/playerDimensionChange/playerGameModeChange/playerJoin/pressurePlatePush/projectileHitEntity/gameRuleChange/virtualContainerClose/virtualContainerItemChange> [eventType: beforeEvent/afterEvent]`**  
Toggles tracking for the specified event. Each time the event occurs, the tracker will increment. You can view the trackers' count in realtime in the InfoDisplay by enabling the `eventTrackers` InfoDisplay rule. If you need to find the names of some events, use these links: [beforeEvents](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/worldbeforeevents?view=minecraft-bedrock-experimental), [afterEvents](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/worldafterevents?view=minecraft-bedrock-experimental). If the last argument is not specified, afterEvent is assumed.

### Biome Edges

Finds and displays biome edges in a region.

**Usage: `/biomeedges add [from: Location] [to: Location]`**  
Creates a visual representation of biome edges in the specified region. Requires OP.

**Usage: `/biomeedges removelast`**  
Removes the most recently created biome edge visualization. Requires OP.

**Usage: `/biomeedges clear`**  
Removes all biome edge visualizations. Requires OP.

### Simulation Map
Displays a map showing the simulation status of chunks in an area. Ticking chunks are displayed in green and non-ticking chunks are displayed in red. The dimension and x/z coordinates configure the center of the map. The distance argument sets the size of the area to display (in chunks away from the center).

**Usage: `/simmap`**  
Opens a form to set up a map of loaded chunks: its radius, and whether it follows you or stays on a fixed dimension and x/z. The form shows a live preview of the map. From there, send the map to your simulationMap InfoDisplay (enabling it if needed) or print it to chat.

### Hardcoded Spawn Spots

Finds and displays hardcoded spawn spots in the world.

**Usage: `/hss calculate`**  
Finds hardcoded spawn spots (HSSes) near your current position. Stand inside a structure and run this command. Does not work on fortresses. Requires OP.

**Usage: `/hss fortress`**  
Finds HSSes using the mob spawning algorithm. May take a few minutes. Spawns are mocked during the search so no mobs will spawn. Requires OP.

**Usage: `/hss stop`**  
Clears all HSS visualizations. Requires OP.

## Tick

Controls the server tick speed.

**Usage: `/tick mspt [value: Integer]`**  
Slows the tick loop to the given milliseconds-per-tick value. Must be 50 or greater. Requires OP.

**Usage: `/tick step [value: Integer]`**  
Advances N ticks while the tick loop is slowed. Defaults to 1 step if omitted. Requires OP.

**Usage: `/tick reset`**  
Restores tick speed to normal (50 MSPT). Requires OP.

**Usage: `/tick sleep [value: Integer]`**  
Busy-waits for the given number of milliseconds, blocking the tick thread. Requires OP.

> [!NOTE]
> This command cannot make the game run faster. It can only slow it down.
> 
> If you exceed 10,000 mspt, Minecraft will close the world. You can disable this limit on BDS by setting `script-watchdog-enable-shutdown=false` & `script-watchdog-hang-exception=false` in your server.properties file (though it can be unsafe to do so).

## Simulated Player Control

Simulated players are an extension of real players. They can be used to replace real players in many scenarios. They are often used to afk farms, load areas, and more. The set of commands below allow you to precisely control simulated players in your world.

**Usage: `/playerjoin <playername: String>`**  
Make a new simplayer join at your location.

**Usage: `/playerleave <playername: String>`**  
Make a simplayer leave the game.

**Usage: `/playerrejoin <playername: String>`**  
Make a simplayer rejoin at its last location.

**Usage: `/playertp <playername: String>`**  
Make a simplayer teleport to you.

**Usage: `/playerlook <playername: String> [simplayerLookOption: up/down/north/south/east/west/block/entity/me/at/rotation/stop] [x: Float] [y: Float] [z: Float]`**  
Make the simulated player with the given name look at the specified target.

Look Options:  
- `up`, `down`, `north`, `south`, `east`, `west` will make the simulated player look in different cardinal directions.
- `block` and `entity` will make the simulated player look at the block or entity you are looking at.
- `me` will make the simulated player look at you.
- `at <x y z>` will make the simulated player look at the specified coordinates. This does not support relative coordinates.
- `rotation <x y>` will make the simulated player look in the specified rotation.
- `stop` will make the simulated player stop looking at anything.

**Usage: `/playermove <playername: String> [simplayerMoveOption: forward/backward/left/right/block/entity/me/to/stop] [location: Location]`**  
Make the simulated player with the given name move in the specified direction or (navigate) to the specified location. This command uses Minecraft's normal pathfinding system, so the simulated player won't be able to navigate very far very far at once.

Move Options:  
- `forward`, `backward`, `left`, `right` will make the simulated player move continuously relative to the direction they are facing.
- `block` and `entity` will make the simulated player move towards the block or entity you are looking at.
- `me` will make the simulated player move towards you.
- `to <location: x y z>` will make the simulated player move towards the specified coordinates.
- `stop` will make the simulated player stop moving.

**Usage: `/playeraction <playername: String> <simplayerAction: attack/interact/use/build/break/drop/dropstack/dropall/jump> [simplayerTimingOption: once/continuous/interval/after/stop] [ticks: Integer]`**  
Make the simulated player with the given name perform the specified action.

Actions:  
- `attack` will make the simulated player attack the block or entity they are looking at.
- `interact` will make the simulated player interact with the block or entity they are looking at.
- `use` will make the simulated player use the item they are holding.
- `build` will make the simulated player place a block from their inventory at the location they are looking at.
- `break` will make the simulated player break the block they are looking at.
- `drop` will make the simulated player drop one item from their hand.
- `dropstack` will make the simulated player drop the entire stack of items from their hand.
- `dropall` will make the simulated player drop their entire inventory.
- `jump` will make the simulated player jump.

Timing Options:  
If no timing option is specified, the simulated player will perform the action once.
- `once` will make the simulated player perform the action once.
- `after` will make the simulated player perform the action after a delay specified by the last argument.
- `continuous` will make the simulated player perform the action continuously.
- `interval` will make the simulated player perform the action at regular intervals specified by the last argument.
- `stop` will make the simulated player stop performing the action.

**Usage: `/playerselect <playername: String> <slotNumber: Integer>`**  
Make a simplayer select a hotbar slot.

**Usage: `/playersprint <playername: String> <shouldSprint: Boolean>`**  
Make a simplayer start or stop sprinting.

**Usage: `/playersneak <playername: String> <shouldSneak: Boolean>`**  
Make a simplayer start or stop sneaking.

**Usage: `/playerstop <playername: String>`**  
Make a simplayer stop doing all actions.

**Usage: `/playerswapheld <playername: String>`**  
Swap the held item of a simplayer with your held item.

**Usage: `/playerinventory <playername: String>`**  
Print the inventory of a simplayer.

**Usage: `/playerprefix <prefix: String>`**  
Set a prefix for simplayer nametags. Use '-none' to clear.

## Hopper Counters

Hopper Counters are a great way to count items and test farm rates. There are 16 channels, each named after a Minecraft wool color (red, cyan, light_blue, etc.). To get set up with a hopper counter, just place a hopper that faces into a wool block. When you place down your first hopper counter, a timer which is used to calculate item rates starts. Note: A hopper counter will only be created when you place it down, not when the two blocks are connected in other ways (pistons, structure blocks, cloning, etc.). This can easily be accounted for by just breaking and replacing the wool or hopper after cloning or, as in the case with a piston, moving a hopper above the hopper connected to the wool block.

**Usage: `./counter`**  
Displays information about the item counts in each channel. This includes metrics like the total items and items per hour, and the same divided up into individual item types. Alias: **`./ct`**

**Usage: `./counter [color/all]`**  
Does the same as `./counter`, but displays info for only one channel. Using the `all` keyword has exactly the same behavior as `./counter`. Alias: **`./ct <color>`** This command can also be triggered with the vanilla command `/scriptevent canopy:counter [color]` (ie. in a command block).

**Usage: `./counter [color/all] realtime`**  
Displays information about the item counts using real-world time instead of Minecraft tick-based time to do rate calculations. Alias: **`./ct realtime`**, **`./ct <color|all> realtime`**

**Usage: `./counter [color/all] <count/hr/min/sec>`**  
Changes the mode of a channel while tracking hopper counters in the InfoDisplay. `count` displays a count of every item that passes through. `hr`, `min`, `sec` displays the number of items per hour, minute, and second respectively. Alias: **`./ct <color|all> <count|hr|min|sec>`**

**Usage: `./counter [color/all] reset`**  
Resets the count of all channels to zero and restarts the timer. Alias: **`./ct [color|all] reset`**. This command can also be triggered with the vanilla command `/scriptevent canopy:counter [color|all] reset` (ie. in a command block).

**Usage: `./counter [color/all] remove`**  
Removes all known hoppers in the specified channel or all channels. This will also reset the timer for that channel or all channels. Alias: **`./ct remove`**, **`./ct <color|all> remove`** This command can also be triggered with the vanilla command `/scriptevent canopy:counter [color|all] remove` (ie. in a command block).

**In the InfoDisplay**  
Hopper Counters can be viewed in the InfoDisplay in real-time. By enabling the `hopperCounterCounts` rule in the InfoDisplay, all active hopper counter channels will show up in your InfoDisplay.

## Hopper Generators

Hopper Generators are a great way to generate items and test farm rates. There are 16 channels, each named after a Minecraft wool color (red, cyan, light_blue, etc.). To get set up with a hopper generator, just place a wool block above a hopper and then place an item in the hopper. When you place down your first hopper generator, a timer which is used to calculate item rates starts. Note: A hopper generator will only be created when you place it down, not when the two blocks are connected in other ways (pistons, structure blocks, cloning, etc.). This can easily be accounted for by just breaking and replacing the wool or hopper after cloning or, as in the case with a piston, moving a hopper below the hopper connected to the wool block.

**Usage: `./generator`**  
Displays information about the item counts in each channel. This includes metrics like the total items and items per hour, and the same divided up into individual item types. Alias: **`./gt`**

**Usage: `./generator [color/all]`**  
Does the same as `./generator`, but displays info for only one channel. Using the `all` keyword has exactly the same behavior as `./generator`. Alias: **`./gt <color>`** This command can also be triggered with the vanilla command `/scriptevent canopy:generator [color]` (ie. in a command block).

**Usage: `./generator [color/all] realtime`**  
Displays information about the item counts using real-world time instead of Minecraft tick-based time to do rate calculations. Alias: **`./gt realtime`**, **`./gt <color|all> realtime`**

**Usage: `./generator [color/all] reset`**  
Resets the count of all channels to zero and restarts the timer. Alias: **`./gt [color|all] reset`**. This command can also be triggered with the vanilla command `/scriptevent canopy:generator [color|all] reset` (ie. in a command block).

**Usage: `./generator [color/all remove`**  
Removes all known hoppers in the specified channel or all channels. This will also reset the timer for that channel or all channels. Alias: **`./gt remove`**, **`./gt <color|all> remove`** This command can also be triggered with the vanilla command `/scriptevent canopy:generator [color|all] remove` (ie. in a command block).

## Spawn Tracking

This command allows you to track mob spawning in your worlds and farms. It can be used to track all entities or specific mobs, and can even be used to track mob spawning rates in a specific area.

**Usage: `./spawn entities`**  
Displays a list of all entities & their positions in the world.

**Usage: `./spawn recent [mobName]`**  
Displays all mob spawns from the last 30s. Specify a mob name to filter.

**Usage: `./spawn tracking start [x1 y1 z1] [x2 y2 z2]`**  
Starts tracking mob spawns. Specify coords to track within an area.

**Usage: `./spawn tracking <mobName> [x1 y1 z1] [x2 y2 z2]`**  
Starts spawn tracking for a specific mob. Specify coordinates to track a specific area. Run this command again with a new mob name to track multiple mobs types at once.

**Usage: `./spawn tracking`**  
Displays statistics about mob spawning since spawn tracking started. Mob categories are based on population control.

**Usage: `./spawn tracking stop`**  
Displays statistics about mob spawning since spawn tracking started and then stops spawn tracking.

**Usage: `./spawn mocking <true/false>`**  
Allows the spawning algorithm to continue running while no mobs spawn. Useful for getting an upper bound on your farm's rates while tracking spawns. Requires OP.

## Lifetime Tracking

This command allows you to track the lifetime and spawning / removal reasons of entities and items in your world. It is particularly useful for debugging and optimizing mob farms.

**Usage: `/lifetimetracking [lifetimeTrackingActions: start/stop/restart]`**  
Start and stop tracking entity lifetime and spawn/removal reasons. Requires OP.

**Usage: `/lifetimequery [entityType: EntityType] [lifetimeQueryActions: lifetime/spawning/removal/realtime] [useRealTime: Boolean]`**  
Queries lifetime tracking data for the specified entity type. You can choose to see lifetime, spawning, removal statistics, or a summary of all three. Adding the `useRealtime` argument will calculate rates based on real-world time instead of tick-based time. Requires OP.

**Usage: `/lifetimequeryitem <itemType: ItemType> [lifetimeQueryActions: lifetime/spawning/removal/realtime] [useRealTime: Boolean]`**  
Queries lifetime tracking data for the specified item entity type. You can choose to see lifetime, spawning, removal statistics, or a summary of all three. Adding the `useRealtime` argument will calculate rates based on real-world time instead of tick-based time. Requires OP.

## Warps

Warps are simple teleport locations that can be set by any player. They are global, so any player can teleport to a warp once it has been created. These commands are particularly useful in a CMP (Creative Multi-Player) setting. Warps cannot be added, removed, or teleported to while in survival mode unless the `commandWarpSurvival` rule is enabled.

**Usage: `./warp <add/remove> <name>`**  
Adds or removes a warp. Alias: **`./w <add|remove> <name>`**

**Usage: `./warp <name>`**  
Teleports you to a warp. Alias: **`./w <name>`**

**Usage: `./warps`**  
List all available warps.

## Quality of Life

### Butcher

**Usage: `/butcher [entity: EntitySelector]`**  
Instantly removes entities without dropping their items. If the entity argument is unspecified, the entity you are looking at is assumed. Requires OP.

### Camera

Allows you to switch to a survival-friendly spectator mode, or set up a tripod to view your work on-demand.

Place a camera, toggle viewing your placed camera, or toggle a survival-friendly spectator mode.

**Usage: `/cam place`**  
Places down a camera for you to view later on.

**Usage: `/cam view`**  
Toggles viewing your placed camera. Your player will still be able to move around and interact as normal while viewing your placed camera.

**Usage: `/cam spectate`**  
Toggles a survival-friendly freecam. It switches you to spectator mode with night vision and conduit power. When you are finished, just run the command again to return to your original position. Alias: **`/cs`**

**Usage: `/cs [player: PlayerSelector]`**  
Alias for `/cam spectate`. Use the player argument to spectate another player (requires OP).

### Claim Projectiles

**Usage: `/claimprojectiles [radius: Integer] [player: PlayerSelector]`**  
Makes you (or another specified player) the owner of all projectile within a certain block radius. If no radius is specified, the default is 25 blocks.

### Cleanup

**Usage: `/cleanup [radius: Integer]`**  
Removes all items and xp orbs within 50 blocks, or at a specified distance. Alias: **`/k`** Requires OP.

### Dimensional Teleport

**Usage: `/dtp <dimension: enum> [destination: Location] [victim: EntitySelector]`**  
Teleports entities to the specified dimension. If you include coordinates, the victim will be teleported to those coordinates in the specified dimension, otherwise coordinates will keep your current coordinates in the new dimension. Coordinates are converted like a nether portal when changing between the nether and the overworld. When the victim argument is empty, the command sender is assumed. Requires OP.

### Gamemode

**Usage: `/c`**  
Set your gamemode to creative. Requires OP.

**Usage: `/s`**  
Set your gamemode to survival. Requires OP.

**Usage: `/a`**  
Set your gamemode to adventure. Requires OP.

**Usage: `/sp`**  
Set your gamemode to spectator. Requires OP.

### Jump

**Usage: `/jump`**  
Teleports you to the block you are currently looking at with a maximum range of 64 chunks. Alias: **`/j`** Requires OP.

### Loop

**Usage: `/loop <times: Integer> <command: String>`**  
Runs the specified command a certain number of times in a single tick. Note that the looped command must be encased in quotes. Requires OP.

### Quick Fill Mode

Changes your current Quick Fill mode.

**Usage: `/quickfillmode bulk`**  
Sets the active mode to Bulk. Bulk mode moves all items that match the item in your hand.

**Usage: `/quickfillmode clipboard`**  
Sets the active mode to Clipboard. Clipboard mode allows you to copy a container's contents to your clipboard by hitting the container and move items that match your clipboard by interacting with a container. Clipboards also support wildcards items (decided with the UI at copy time), which will be replaced with the itemtype in your hand when you paste the clipboard.

**Usage: `/quickfillmode logicalBulk`**  
Sets the active mode to Logical Bulk. Logical Bulk mode moves all items that match the dominant item in a container.

**Usage: `/quickfillmode merge`**  
Sets the active mode to Merge. Merge mode moves all items that match any item already in the container.

### Re-Test

**Usage: `/retest`**  
Resets spawn tracking, hopper counters, and hopper generators. This is great if you want to restart a test for a machine or farm!

### Sit

**Usage: `/sit`**  
Makes your player sit down.

### Velocity

**Usage: `/velocity <victim: EntitySelector> <velocityAction: query/add/set> [x: Float] [y: Float] [z: Float]`**  
Affect the velocity of entities. Requires OP.


## Unlisted Commands

### peekdisplay
**Usage: `/peekdisplay [searchTerm: String]`**  
Sets the search term your peekInventory InfoDisplay highlights. Run it without a search term to clear it.

### playerglide
**Usage: `/playerglide <playername: String> <shouldGlide: Boolean>`**  
Make a simplayer start or stop gliding with an Elytra.