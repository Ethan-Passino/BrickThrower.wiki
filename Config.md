# Config
In this page we will be describing everything in the Config and what you can do with it.

[Home Page](https://github.com/Twocoolguy/BrickThrower/wiki)

## Version Differences
In 1.13, item ids were changed. This has caused the config to be different on versions 1.12 and below. For the config options "items" and "default-item" they will be different and what you need to supply for different versions will be different. 
For items 1.12 and below you can find them all here: https://helpch.at/docs/1.12.2/index.html?org/bukkit/Material.html
For items 1.13 and above you can find them all here: https://helpch.at/docs/1.13.2/index.html?org/bukkit/Material.html
To get items from a specific version: https://helpch.at/docs/spigot_version/index.html?org/bukkit/Material.html

## Default Config
On versions 1.13 and above this is what the default config (config.yml) looks like:
```
requires-command: true
allow-interacts: false
allow-guis: false
item-damage: 0.0
item-disappear-time: 2
item-name: Heavy Brick
items:
- BRICK
- NETHER_BRICK
default-item: BRICK
bricks-given: 10
reload-enabled: true
item-velocity-multiplier: 1.0
kb-velocity-multiplier: 1.0
```
On versions 1.12 and below, it looks like this:
```
requires-command: true
bricks-given: 10
reload-enabled: true
item-name: Heavy Brick
items:
- CLAY_BRICK
- NETHER_BRICK_ITEM
default-item: CLAY_BRICK
item-disappear-time: 2
item-damage: 0.0
allow-interacts: false
allow-guis: false
item-velocity-multiplier: 1.0
kb-velocity-multiplier: 1.0
```

## bricks-given
bricks given (which is the number of bricks you get from /brickthrower get [material]) can really be any number you want it to be (as long as it is in the integer limit), though certain numbers can cause errors or just cause nothing to happen. There is not really anything special about it. It has a default value of 10.

## reload-enabled
This option in the config is basically a boolean that has the ability to reload the plugin in-game. While you still would need the permission to run the command, if this is set to false no one in-game could reload the config. The only ways you can bypass that are by reloading the server, restarting the server, or running the reload command in console. 

## item-name
This option allows you to change the name of the item you get from /brickthrower get [material]. It is a string, you can set it to anything you desire.

## items
This is a list of strings in our config that lists all the materials that you can use from /brickthrower get [material]. (Basically this is all the materials you can use with the command, which can be listed out in /brickthrower list). You must have the item string correctly for this to work. You can have any item in Minecraft in this list. This is one of the few config options that are different depending on the version of the server that you are on because of the id changes in 1.13.

## default-item
This is basically the same as "items" but this is the item you get when you do not specify a material (basically when you run just /brickthrower get). This is one of the few config options that are different depending on the version of the server that you are on because of the id changes in 1.13.

## item-disappear-time
This basically is a number in seconds of how long until after the item is thrown will disappear. This can be anything you want. If you specify a number zero or under this will be disabled and you will be able to just pick the item back up. However if it comes into contact with an living entity (and damage is not set to 0) it will remove it and you will not be able to pick it back up.

## item-damage
This config option is the damage that is done to a livingentity (cow, enderman, player, [while alive]) when it comes into contact with the item that is thrown. You can do any double number you want. If the number is 0.0 or under damaging of livingentities will be disabled. 

## allow-interacts
This is basically a flag that will either allow or deny interactions with brickthrower items. The default value is set to false.

## allow-guis
This config option is a flag that will either allow or deny gui brickthrower item prevention. The default value is set to false.

## requires-command
This config option is a flag that determines if bricks from the command are the only ones that can be thrown. If this is set to false, any brick can be thrown. If it is set to true only bricks/items from the command /brickthrower get will work. The default value is set to true. 

## item-velocity-multiplier
This config option allows you to change the velocity of the item when it is thrown based on the multiplier.

## kb-velocity-multiplier
This config option allows you to change the knock back velocity an entity takes when it is hit by an item from the plugin.

[Home Page](https://github.com/Twocoolguy/BrickThrower/wiki)