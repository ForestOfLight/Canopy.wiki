<p align="center">
<img src="./logo.png" alt="pack_icon" width="150"/>
</p>

**Table of Contents:**
- [coords](#coords)
- [cardinalFacing](#cardinalfacing)
- [facing](#facing)
- [chunkCoords](#chunkcoords)
- [slimeChunk](#slimechunk)
- [velocity](#velocity)
- [speed](#speed)
- [tps](#tps)
- [entities](#entities)
- [light](#light)
- [biome](#biome)
- [worldDay](#worldday)
- [timeOfDay](#timeofday)
- [sessionTime](#sessiontime)
- [moonPhase](#moonphase)
- [eventTrackers](#eventtrackers)
- [hopperCounterCounts](#hoppercountercounts)
- [simulationMap](#simulationmap)
- [lookingAt](#lookingat)
- [signalStrength](#signalstrength)
- [blockStates](#blockstates)
- [peekInventory](#peekinventory)

---

Only rules that are enabled will be calculated. All rules are disabled by default.

## coords
Shows the coordinates of the player truncated at 2 decimal places.

## cardinalFacing
Shows which direction the player is facing using cardinal directions N, S, E, W & the coordinate direction (ex. N (-z)).

## facing
Shows your facing direction in yaw and pitch using degrees.

## chunkCoords
Shows the coordinates of the chunk you are in and your relative position within that chunk.

## slimeChunk
Shows whether the chunk you are standing in is a slime chunk (only displays when true).

## velocity
Shows your current x, y, and z velocities in meters per tick.

## speed
Shows the player's current speed in blocks per second. This is calculated using the player's velocity vector.

## tps
Shows the server's current ticks per second (TPS).

## entities
Shows the number of entities in front of your player. This is roughly your screen size, but not exactly. If there are many entities in the world, having this enabled may cause lag.

## light
Shows the general light level and sky light level of the block where your foot is.

## biome
Shows the biome of the block where your foot is.

## worldDay
Shows the count of Minecraft days since the world began.

## timeOfDay
Shows the Minecraft day-cycle time as a 12-hour digital clock time.

## sessionTime
Shows the time since you joined the world.

## moonPhase
Shows the current phase of the moon.

## eventTrackers
Shows the counts of currently tracked events. (Tracking is controlled with `./trackevent`.)

## hopperCounterCounts
Shows all active hopper counters in their respective colors. You can change the mode of each channel to display how many items it's receiving per hour, minute, or second instead of the normal count.

## simulationMap
Displays a map showing the simulation status of chunks in an area. By default, the map is centered on the player, but can be configured using the `./simmap display` command.

## lookingAt
Shows the name of the block or entity you're currently looking at. When looking at redstone dust, it will also show the signal strength.

## signalStrength
Shows redstone signal strength of any block which has redstone power.

## blockStates
Shows the block states of the block you are currently looking at. Especially useful for [Construct](https://github.com/ForestOfLight/Construct), which shows you the desired block states while you build. Includes whether the block is waterlogged.

## peekInventory
Shows the inventory of the block or entity you're looking at. Can be particularly useful for debugging containers in spectator mode. Must be enabled with the `allowPeekInventory` global rule.
