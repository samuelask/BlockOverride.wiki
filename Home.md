### Welcome to the BlockOverride wiki!

## Using the mod:

Example of a config:


`Configuration file`
 
`blocks {`

     List of blocks to override.
     Format: modid:blockname=hardness,resistance
     Example: minecraft:obsidian=5.0,1200.0
     Note: Bedrock has a hardness of -1.0 by default, and resistance of 3600000.0
     Setting hardness to -1.0 may make blocks unbreakable (like bedrock).
    S:blockSettings <
    eextra:concrete_barricade=-1,3600000
    >
    }
--------------------------------------------------------------------------

This makes it so this concrete_barricade block from the mod "eextra" (Scape and run: Dimension) has a hardness of -1, and a resistance of 3600000. Effectivaly making it into bedrock.

You can of course go the other way around, this for example would make bedrock as weak like a grass block:
minecraft:bedrock=0.6,0.6

## Commands
You can use the command `/blockoverride_reload` to reload the config ingame, changes will take affect immediately.
## Development
I want to expand this mod in the future to be able to change more block properties.
Also to maybe add more commands, like directly adding a block you are holding in hand without to go into the config to add the block.
