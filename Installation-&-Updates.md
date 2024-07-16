<p align="center">
<img src="./logo.png" alt="pack_icon" width="150"/>
</p>

# Installation

After downloading the .mcaddon from the [Releases](https://github.com/ForestOfLight/Canopy/releases) page, either open the file to have it automatically be installed into Minecraft. Optionally, you can also extract the .mcaddon file and the .mcpack files inside and place the "Info Display [BP]" folder in your `com.mojang > behavior_packs` folder and the "Info Display [RP]" folder in your `com.mojang > resource_packs` folder.

To add the pack to a world, simply add the behavior and resource packs to it and enable the "Beta APIs" experiment toggle.

Once your world is all set, you should see a short welcome message pop up (provided the world doesn't take too long to load). Then, all commands can be accessed with a preceding `./`. Try `./help` to make sure it works! After making yourself an admin using `/tag @s add CanopyAdmin` (gives access to `./feature`), head over to the [Commands](./Commands) page to learn more.

# Updating

To update the pack, download the .mcaddon from the [Releases](https://github.com/ForestOfLight/Canopy/releases) page. Then, either open the file to have it automatically installed or replace the pack folders manually in your `com.mojang` folder.

Normally, this pack should work fine after a pack update (*not* a Minecraft update). If you find that things are not working correctly after an update, run `./resetall` to reset all of the pack's data. NOTE: It is impossible to reset the data of any player who is not online when you run this command.