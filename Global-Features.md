<p align="center">
<img src="./logo.png" alt="pack_icon" width="150"/>
</p>

**Table of Contents:**
- [allowSpawnMocking](#allowspawnmocking)
- [armorStandRespawning](#armorstandrespawning)
- [camera](#camera)
- [claimprojectiles](#claimprojectiles)
- [dupeTnt](#dupetnt)
- [flippinArrows](#flippinarrows)
- [hardcodedTntPrimeMomentum](#hardcodedtntprimemomentum)
- [hopperCounters](#hoppercounters)
- [hotbarSwitching](#hotbarswitching)
- [jump](#jump)
- [noExplosionBlockDamage](#noexplosionblockdamage)
- [noTileDrops](#notiledrops)
- [noTntPrimeMomentum](#notntprimemomentum)
- [pickupOnMine](#pickuponmine)
- [pistonBedrockBreaking](#pistonbedrockbreaking)
- [renewableSponge](#renewablesponge)
- [summontnt](#summontnt)
- [universalChunkLoading](#universalchunkloading)
- [warp](#warp)

---

> [!IMPORTANT]
> All features are disabled by default. To enable the use of the `./feature` command, you must give yourself the `CanopyAdmin` tag using `/tag @s add CanopyAdmin`.

## allowSpawnMocking
Determines whether the `./spawn mocking <true/false>` command can be used or not.

## armorStandRespawning
Enables/disables armor stands dropping their items and respawning when broken by a projectile. This feature is useful for sorting items with armor stands.

## camera
Enables/disables the camera command.

## claimprojectiles
Enables/Disables the claimprojectiles command.

## dupeTnt
Enables/disables tnt duping. To dupe a block of tnt, it must be moved by a piston, adjacent to a note block, and then ignited. The tnt will drop with the normal priming momentum (unless changed by another feature) in block below where it was ignited. To get a sense for it, try a setup similar to the image below. Also note that using this feature alongside `noTntPrimeMomentum` or `hardcodedTntPrimeMomentum` will cause a 1-gametick slowdown before the tnt drops.
![Dupe TNT Example](./exampleAssets/dupeTnt.png)

## flippinArrows
Right clicking blocks with an arrow in your hand will flip, rotate, or open them. Additionally, keeping the arrow in your offhand while placing blocks will place them down the opposite direction they would normally face.

## hardcodedTntPrimeMomentum
When enabled, this feature will give all tnt the maximum priming momentum in a random direction. Good for testing tnt-based contraptions in a more controlled environment.

## hopperCounters
Enables/disables the counter command and the counting of items. Disabling hopperCounters will also reset them.

## hotbarSwitching
This feature allows you to quickly switch between multiple hotbars. With an arrow in the top right of your inventory, crouch and change hotbar slots to switch out your hotbar for a different one. This essentially lets you scroll through your different hotbars. Cannot be used while in survival.
**hotbarSwitchingInSurvival**
Enables/disables the use of the hotbarSwitching feature while in Survival mode. Depends on the hotbarSwitching feature.

## jump
Enables/disables the jump command. Cannot be used while in Survival mode.  
**jumpInSurvival**  
Enables/disables the use of the jump command while in Survival mode. Depends on the jump feature.

## noExplosionBlockDamage
Enables/disables explosion block damage. Explosions will still damage entities but will not break blocks when this is enabled.

## noTileDrops
Enables/disables items dropping from blocks when breaking them in creative mode. Why use this instead of the vanilla gamerule? Because it also removes blocks that drop from inventories.

## noTntPrimeMomentum
Enables/disables the randomized momentum when a tnt block gets primed. Good for testing tnt-based contraptions in a more controlled environment.

## pickupOnMine
Enables/disables the automatic pickup of items that drop when you break a block.

## pistonBedrockBreaking
Enables/disables the ability to break bedrock with pistons. To break bedrock, place a piston facing away from the bedrock block, and then power the piston. The piston will extend into the bedrock and, when retracted, will break the bedrock block. The piston will also drop as an item.

## renewableSponge
When enabled, guardians struck by lightning will transform into elder guardians.

## summontnt
Enables/disables the summontnt command.

## universalChunkLoading
Enables/disables minecarts simulating a 5x5 chunk area around them for ten seconds after they are spawned. If the minecart is removed before the ten seconds are up, the simulation area will be removed with it.

## warp
Enables/disables the warp and warps commands. Cannot be used while in Survival mode.  
**warpInSurvival**  
Enables/disables the use of the warp command while in Survival mode. Depends on the warp feature.