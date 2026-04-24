<p align="center">
<img src="./logo.png" alt="pack_icon" width="150"/>
</p>

**Table of Contents:**
- [Help](#help)
- [Global Rule Setting](#global-rule-setting)
- [InfoDisplay Rule Setting](#infodisplay-rule-setting)
- [Game Information](#game-information)
  - [Version Info](#version-info)
  - [Data](#data)
  - [Debug Entity](#debug-entity)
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
  - [Re-Test](#re-test)
  - [Sit](#sit)
  - [Velocity](#velocity)

---

**Before Reading Onward:**

Some commands are prefixed with `./` and some are prefixed with `/`. The `/` commands are vanilla commands that support autocomplete and can (usually) be run in command blocks. The `./` commands are **Canopy**-specific commands that can be run in chat. **Canopy** is currently in the process of transitioning all `./` commands to `/` commands, so some commands may still use `./`. 

## Help

{{help}}

This only includes `./` commands. To see a list of `/` commands, use the vanilla `/help` command.

## Global Rule Setting

Manages which global rules are enabled. These are global rules that affect all players and can be toggled by opped players.

{{canopy}}

## InfoDisplay Rule Setting

Manages which InfoDisplay rules are enabled for you. These are per-player rules and do not affect other players.

{{info}}

{{i}}

## Game Information
These commands will help you gather information about the world around you.

### Version Info

See [Global Rule Setting](#global-rule-setting) for version info.

### Data

{{data}}

### Debug Entity

{{debugentity}}

Numerical properties: `age`, `breath`, `container`, `effects`, `equipment`, `exhaustion`, `flyspeed`, `friction`, `growup`, `headlocation`, `health`, `hunger`, `id`, `isclimbing`, `isfalling`, `isillagercaptain`, `isinwater`, `isonground`, `issleeping`, `issneaking`, `issprinting`, `isswimming`, `isvalid`, `item`, `lavamovement`, `leash`, `location`, `nametag`, `onfire`, `projectile`, `pushthrough`, `ride`, `riding`, `rotation`, `saturation`, `scale`, `skinid`, `speed`, `tame`, `target`, `tnt`, `typeid`, `families`, `variant`, `velocity`, `viewdirection`, `wantsjockey`

Visual properties: `attackbox`, `collisionbox`, `hitbox`, `eyelevel`, `viewdirectionvector`

### Distance
Calculates the cartesian, flat cartesian, and manhattan distances between two points.

{{distance}}

{{d}}

### Entity Density

{{entitydensity}}

### Health

{{health}}

### Log

{{log}}

### Peek

{{peek}}

### Position

{{pos}}

### Track Events

{{trackevent}}

### Biome Edges

{{biomeedges}}

### Simulation Map

{{simmap}}

### Hardcoded Spawn Spots

{{hss}}

Fortress mode uses the mob spawning algorithm, so it may take a few minutes to identify all of them. For speed, spawns are mocked while the search is running, so no mobs will spawn while finding HSSes.

## Tick

{{tick}}

> [!NOTE]
> This command cannot make the game run faster. It can only slow it down.
> 
> If you exceed 10,000 mspt, Minecraft will close the world. You can disable this limit on BDS by setting `script-watchdog-enable-shutdown=false` & `script-watchdog-hang-exception=false` in your server.properties file (though it can be unsafe to do so).

## Hopper Counters

Hopper Counters are a great way to count items and test farm rates. There are 16 channels, each named after a Minecraft wool color (red, cyan, light_blue, etc.). To get set up with a hopper counter, just place a hopper that faces into a wool block. When you place down your first hopper counter, a timer which is used to calculate item rates starts. Note: A hopper counter will only be created when you place it down, not when the two blocks are connected in other ways (pistons, structure blocks, cloning, etc.). This can easily be accounted for by just breaking and replacing the wool or hopper after cloning or, as in the case with a piston, moving a hopper above the hopper connected to the wool block.

{{counter}}

{{ct}}

**In the InfoDisplay**  
Hopper Counters can be viewed in the InfoDisplay in real-time. By enabling the `hopperCounterCounts` rule in the InfoDisplay, all active hopper counter channels will show up in your InfoDisplay. Additionally, you can change whether each channel is set to display how many items its receiving per hour, minute, or second instead of the normal count using the command below.

## Hopper Generators

Hopper Generators are a great way to generate items and test farm rates. There are 16 channels, each named after a Minecraft wool color (red, cyan, light_blue, etc.). To get set up with a hopper generator, just place a wool block above a hopper and then place an item in the hopper. When you place down your first hopper generator, a timer which is used to calculate item rates starts. Note: A hopper generator will only be created when you place it down, not when the two blocks are connected in other ways (pistons, structure blocks, cloning, etc.). This can easily be accounted for by just breaking and replacing the wool or hopper after cloning or, as in the case with a piston, moving a hopper below the hopper connected to the wool block.

{{generator}}

{{gt}}

## Spawn Tracking

This command allows you to track mob spawning in your worlds and farms. It can be used to track all entities or specific mobs, and can even be used to track mob spawning rates in a specific area.

{{spawn}}

## Lifetime Tracking

This command allows you to track the lifetime and spawning / removal reasons of entities and items in your world. It is particularly useful for debugging and optimizing mob farms.

{{lifetimetracking}}

{{lifetimequery}}

{{lifetimequeryitem}}

## Warps

Warps are simple teleport locations that can be set by any player. They are global, so any player can teleport to a warp once it has been created. These commands are particularly useful in a CMP (Creative MultiPlayer) setting. Warps cannot be added, removed, or teleported to while in survival mode unless the `commandWarpSurvival` rule is enabled.

{{warp}}

{{w}}

{{warps}}

## Quality of Life

### Butcher

{{butcher}}

### Camera

Allows you to switch to a survival-friendly spectator mode, or set up a tripod to view your work on-demand.

{{cam}}

{{cs}}

### Claim Projectiles

{{claimprojectiles}}

### Cleanup

{{cleanup}}

### Dimensional Teleport

{{dtp}}

### Gamemode

{{c}}

{{s}}

{{a}}

{{sp}}

### Jump

{{jump}}

### Loop

{{loop}}

### Re-Test

{{retest}}

### Sit

{{sit}}

### Velocity

{{velocity}}
