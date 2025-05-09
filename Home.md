### Welcome to the BlockOverride wiki!

## Using the mod:

Using the mod is very simple, you can either edit blocks manually in the config or ingame using commands.
Lets go over the config first.

### Example of a config:




    S:blockSettings <
        eextra:concrete_barricade=-1.0,3600000.0
     >

 


 `Format: modid:blockname=hardness,resistance`

Bedrock has a hardness of -1.0 by default, and resistance of 3600000.0

Setting hardness to -1.0 may make blocks unbreakable (like bedrock).



This makes it so this concrete_barricade block from the mod "eextra" (Scape and run: Dimension) has a hardness of -1, and a resistance of 3600000. Effectively making it into bedrock.

You can of course go the other way around, this for example would make bedrock as weak like a grass block:

`minecraft:bedrock=0.6,0.6`

## Commands
* `/blockoverride help` Shows all commands and what they do.
* `/blockoverride reload` Reloads the block override config. (Useful for more manual control, you dont need to reload the config after using `add`or `remove`)
* `/blockoverride add` Adds the block in your hand to the config. Will be used like this: `/blockoverride add <hardness|resistance> <value>`
* `/blockoverride remove` Removes the block in your hand from the config.
* `/blockoverride get` Gets the Hardness and Resistance value from the block in your hand.
* `/blockoverride list` Lists all blocks that are currently overridden.

## Development
I want to expand this mod in the future to be able to change more block properties.
