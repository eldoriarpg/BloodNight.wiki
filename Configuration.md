<!--ToC-->
* [Config Structure](#config-structure)
* [Config consistency](#config-consistency)
* [Version](#version)
* [General Settings](#general-settings)
* [World Settings](#world-settings)
  * [Boss Bar Settings](#boss-bar-settings)
  * [Night Selection](#night-selection)
  * [Night Settings](#night-settings)
 
<!--/ToC-->
Welcome to the configuration page.\
Blood Nights is highly configurable. This results in a large config. The config will be set up with some reasonable default values, which you might want to change. So please read this section carefully.



# Config Structure
The config is structured in two main parts.\
The `generalSettings`  which manage the general behavior of the plugin and some other general things.\
The `worldSettings` which manages the behavior of the plugin in each of your worlds.

You will find a complete overview about the config structure below. Most of the values can be manages via ingame commands. this is highly recommended if possible.

```
config.yml
┣━ version #the version number
┣━ generalSettings
  ┣━ language
  ┣━ broadcastLevel
  ┣━ broadcastMethod
  ┣━ mobTick
  ┣━ blindness
  ┣━ joinWorldWarning
  ┗━ debug
┗━ worldSettings # manages general settings for the plugin in a world
  ┣━ worldName
  ┣━ enabled
  ┣━ creeperBlockDamage
  ┣━ bossBarSettings # manages the layout and appearance of the boss bar
    ┣━ enabled
    ┣━ title
    ┣━ color
    ┗━ effects
  ┣━ night selection # manages in which way the plugin decides if a night is a blood night or not
    ┣━ nightSelectionType
    ┣━ probability
    ┣━ phases
    ┣━ interval
    ┗━ curInterval
  ┣━ night settings # manages the behavior of the plugin during a blood night
    ┣━ skippable
    ┣━ nightBegin
    ┣━ nightEnd
    ┣━ startCommands
    ┣━ endCommands
    ┣━ overrideNightDuration
    ┗━ nightDuration
  ┣━ mobSettings
    ┣━ vanillaMobSettings
       ┣━ damageMultiplier
       ┣━ healthMultiplier
       ┣━ dropMultiplier
       ┣━ vanillaDropMode
       ┗━ dropAmount
    ┣━ displayMobNames
    ┣━ monsterDamageMultiplier
    ┣━ monsterHealthModifier
    ┣━ experienceMultiplier
    ┣━ forcePhantoms
    ┣━ spawnPercentage
    ┣━ defaultDrops
    ┣━ naturalDrops
    ┣━ dropAmount
    ┗━ mobTypes
      ┗━ mobType # list of different mob types.
        ┣━ mobName
        ┣━ displayName
        ┣━ active
        ┣━ dropAmount
        ┣━ overrideDefaultDrops
        ┣━ drops
        ┣━ healthModifier
        ┣━ health
        ┣━ damageModifier
        ┗━ damage
```

# Config consistency
Every time you load the plugin the config will be loaded and safed afterwards. The config will only safe valid parts. so if you think you fucked up the config a bit just safe it and reload the plugin. this will remove invalid sections. However it is highly recommended to only edit the config if no ingame command is available for this part. 

# Version
This is the version number. If you change it by yourself this can and will cause unexpected issues like wiping your config and other stuff.

# General Settings
The general settings can NOT be edited via ingame commands.

**language** `default: en_US`\
Valid values: `en_US`, `de_DE`, `any own language file`\
This will change the language of the plugin. If you want you, can create your own language file in the messages directory.\
Please use a valid language code consisting of two characters `xx` or four `xx_xx`. If your language file misses some keys the plugin will use the fallback language `en_US`

**broadcastLevel** `default: SERVER`\
Valid Values: `SERVER`, `WORLD`, `NONE`\
Defines the broadcast level, when a blood night starts or ends.\
`SERVER` will broadcast it to all players on the server.\
`WORLD` will broadcast it to all players in the world where the blood night state changed.\
`NONE` will disable any broadcast.

**broadcastMethod** `default: SUBTITLE`\
Valid Values: `CHAT`, `TITLE`, `SUBTITLE`\
Defines in which way the broadcast should be send.

**mobTick** `default: 5`  
Defines how often a special mob should be receive a plugin tick.\
The plugin tick controls the behavior of a special mob in many ways. Changing this can result in unintended behavior from the mobs.\
If you experience high timings as a result from blood night you may want to raise this value, but its highly recommended to leave it like this.

**blindness** `default: true`\
Valid Values: `true`, `false`\
This will enable or disable the blindness effect when a blood night starts or ends.

**joinWorldWarning** `default: true`\
Valid Values: `true`, `false`\
This will disable or enable a warning, when a players joins or leaves a blood world.

**debug** `default: false`\
Valid Values: `true`, `false`\
You like spam and a lot of prints on your console? Set this to true. Otherwise you wont need it...

# World Settings
The world settings are a huge section of settings. Most of them can be changed via ingame commands.

**worldName**\
Don't change this. Just don't do it.

**enabled** `default: false`\
Valid Values: `true`, `false`\
This will enable or disable blood nights in a world. Setting this to false will NOT cancel a currently active blood night. Use the `cancelNight` command for this.

**creeperBlockDamage** `default: false`\
Valid Values: `true`, `false`\
Creeper deal damage through explosions. If you use world guard or any other plugin, which suppresses the explosion of a creeper they will not deal any damage. Setting this to `false` will prevent creepers from making block damage, but still allows them to deal player damage. This counts for all Creepers in a world even when a blood night is not active.

## Boss Bar Settings
**enabled** `default: true`\
Valid Values: `true`, `false`\
Enables or disables the boss bar during a blood night.

**title**\
Set the title of the boss bar. Use `§` for color codes.

**color** `default: RED`\
Valid Values: [look here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html)\
Determines the color of the bar.

**effects** `default: [CREATE_FOG, DARKEN_SKY]`
Valid Values: [look here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarFlag.html)\
Determines effects applied to the player. This is/list an array not a single value.

## Night Selection
_The night selection can't be changed currently via ingame commands. This will be added in the future_\

**nightSelectionType** `default: RANDOM`\
Valid Values: `RANDOM`, `MOON_PHASE`, `INTERVAL`\
This sets the mode which is used to determine if a night will become a blood night or not.

**probability** `default: 60`\
If `RANDOM` is chosen this will set the probability of a blood night. Setting this to 100 means that every night will be a blood night.

**phases** `default: ['0:0', '1:10', '2:20', '3:40', '4:100', '5:40', '6:20', '7:10']`\
If `MOON_PHASE` is chosen this will set the probability of a blood night depending on the current moon phase.\
The moon phase in minecraft is divided into 8 phases, where 0 is a full moon and 4 is a new moon. [wiki](https://minecraft.gamepedia.com/Moon#Phases)

**interval** `default: 5`\
If `INTERVAL` is chosen every Nth night will be a blood night.

**curInterval**\
If `INTERVAL` is chosen this will represent the current count of the interval. Don't change this by yourself.

## Night Settings
The night settings are fully configurable via ingame command `manageNight`

**skippable** `default: false`\
Valid Values: `true`, `false`\
Setting this to false will prevent players from entering a bed during a active blood night.

**nightBegin** `default: 14000`
Valid Values: `0-23999`\
Determines when a night will start. On this tick the plugin will decide if this night will be a blood night or not.

**nightEnd** `default: 23000`
Valid Values: `0-23999`\
Determines when a night will end. On this tick the plugin will end a blood night if active.

**startCommands**\
A list of commands which should be executed on start of a blood night.\
Supported placeholders:
- `{world}` will be replaced with the name of the world

**endCommands**\
A list of commands which should be executed on end of a blood night.\
Supported placeholders:
- `{world}` will be replaced with the name of the world

**overrideNightDuration** `default: false`\
Valid Values: `true`, `false`\
Set this to true if you want to set the duration of a blood night by yourself.\
If set to true the plugin will stop the time in the world and set it by itself.\
_This can probably interfere with plugins, which manage the time of the world by themself. E.G. CMI real world time._

**nightDuration** `default: 600`\
The time a night should last in seconds. This is the time which needs to be passed between start and end tick of the blood night.

