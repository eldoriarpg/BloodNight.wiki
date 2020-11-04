Welcome to the getting started guide.\
This guide will help you to perform a basic setup of blood night.

# Installation
- Make sure you use the required version of spigot or paper (As of 04.11.2020 1.16.x).
- Drop Blood Night into your plugin directory.
- Restart your server.

# Configuration
Now we need to configure the plugin.\
This guide will not provide in depth configuration for the plugin.\
We will only cover mandatory settings which are required for a good play experience.\
You may want to consult our [configuration](Configuration) page if you want to know what a setting does.

## Configuration File
You wont have to change anything in the configuration file in the most cases.\
You may want to change something in the [general settings](Configuration#general-settings), since you can't change these ingame.\
You may also want to use our [preconfigured mob configuration](Preconfigured-Mobs).

**If you added the mobs or did some changes to the general config you have to reload the plugin via `/bn reload`.**

## Permissions
You may want to give yourself the permission `bloodnight.admin.*`.\
See our [Commands & Permission Page](Commands-&-Permissions) for further informations

## Text UIs
This plugin does not use complex command syntax.\
Every setting is wrapped into text uis. If you are not familiar with these uis read [this](Commands-&-Permissions#text-uis).

## Configuring your World.
Use the `/bn manageWorlds` command to open the world configuration.\
The menu will look like this.\
![](https://chojos.lewds.de/Silly_BluejayHake_is_Every.png)\

Click on `enable` next to the world name to enable blood night in a world.

# Configuring general Mobs
The general mob settings can be opened by `/bn manageMobs`. You will always edit the world you are currently in. You can also add the world name to change the settings of another world.

![](https://chojos.lewds.de/Handmade_SilverfoxCuckoo_is_Darkturquoise.png)

You may want to change the spawn percentage.\
You may want to hide the mob names.\

If you used the preconfigured mobs, changing the monster and damage health will have no effect, since they all override the default settings.

But you may want to change the settings of the vanilla mobs and you may want to set a drop mode.

# Configuring Drops
Configuring Drops is quite easy.\
It can be done in general in the `manageMobs` settings or per mob in the `manageMob` settings. See below for the last one.
When you click on [content] a inventory will open.\
![](https://chojos.lewds.de/Firsthand_LynxWolf_is_Orange.png)

![](https://chojos.lewds.de/United_ThrasherBeagle_is_Fabulous.png)

Fill this inventory with the item you want the mobs to drop.\
You may have notices that the example inventories has some items two or three times. This is because the stack size matters. If you put in 4 bones, the mob will drop 4 bones.

After closing the UI click on the weight button.\
![](https://chojos.lewds.de/Damp_ConyXiphiasgladius_is_Snappy.png)\
Every item has a weight now. This can be a value between 1 and 100.\
Raise the value with a left click and lower the value with a right click. Press shift to change the value by 10.\
Close the inventory to save.

