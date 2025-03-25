<p align="center">
<img src="./logo.png" alt="pack_icon" width="150"/>
</p>

# Installation

After downloading the `.mcaddon` from the [Releases](https://www.github.com/ForestOfLight/Canopy/releases) page, follow the instructions below to install the pack. The `.mcaddon` file contains both the behavior and resource packs.

### Automatic Installation:

1. Open the `.mcaddon` file. This should automatically open Minecraft and install the pack.
2. You should now see the pack in your behavior and resource packs list.

### Manual Installation:

1. Change the `.mcaddon` file to a zip file and extract it.
1. Place the `Canopy [BP]` folder in your `com.mojang > behavior_packs` folder.
1. Place the `Canopy [RP]` folder in your `com.mojang > resource_packs` folder.

### To add the pack to a world:

1. Open Minecraft and edit the world.
1. Add the behavior and resource packs to the world.
1. Enable the "Beta APIs" experiment toggle.

Once your world is set up, you should see a welcome message in the chat. All commands can be accessed with a preceding `./`. Try `./help` to make sure it works!

### To manually add the pack to a world:

1. Change the `.mcaddon` file to a zip file and extract it.
1. Place the `Canopy [BP]` folder in your `world_folder > behavior_packs` folder.
1. Open the `Canopy [BP] > manifest.json` and copy the uuid and version from the "header" section.
1. Open the `world_folder > world_behavior_packs.json` and paste the uuid and version into the "pack_id" and "version" fields.
   - For example, your `world_behavior_packs.json` may look like this:

```json
[
	{
		"pack_id" : "7f6b23df-a583-476b-b0e4-87457e65f7c0",
		"version" : [ 1, 3, 8 ]
	}
]
```

5. Place the `Canopy [RP]` folder in your `world_folder > resource_packs` folder.
1. Open the `Canopy [RP] > manifest.json` and copy the uuid and version from the "header" section.
1. Open the `world_folder > world_resource_packs.json` and paste the uuid and version into the "pack_id" and "version" fields.

### To give yourself admin privileges:

1. Run `/tag @s add CanopyAdmin` (this grants access to `./canopy`).  
1. Head to the Commands page to learn more.

# Updating

To update the pack:

1. Download the `.mcaddon` from the Releases page.  
1. Either open the file to have it automatically installed, or replace the pack folders manually in your `com.mojang` folder.

> [!TIP]
> In rare circumstances, updating features can cause data corruption. If things are not working correctly after an update:
>
> - Run `./resetall` to reset all of the pack’s data.  
>
> **Note**: It is impossible to reset the data of any player who is not online when you run this command.