# Modifiers

## Overview

### Modifiers all inherit from the **BaseModifier** class and come in 4 forms:
* **Environmental Modifiers** - general modifiers only based on the world and the player
* **Item Modifiers** - modifiers checked for every item stack in a player's inventory
* **Block Modifiers** - modifiers based on blocks state around a player in a 24 * 8 * 24 area around the player
* **Tile Entity Modifiers** - modifiers based on the tile entities of blocks around the player

## Constructor
The base constructor for a modifier goes like this:
`public BaseModifier(String name, float change, float potency)`
Parameters:
* **String name** - The name of the modifier, currently only used for debugging. There is a `getDisplayName()` method that returns the translated key `tfc:*name*` so you can put entries in lang if you want. Modifiers with the same name will get combined to use the diminishing returns and capping system present in the config file. Make sure to name modifiers accordingly to use the diminishing returns feature.
* **float change** - The heat change this modifier brings to the table. Can be positive or negative. See the overview table for several change values.
* **float potency** - The potency with which the player's temperature should change. Can be positive or negative but be careful with it. This is added to all of the other values for a total value. See the overview table for several change values. 
 
The **EnvironmentalModifier**, **ItemModifier** and **BlockModifier** inherit the **BaseModifier** class directly. **TileEntityModifier** inherits **BlockModifier**.

The **BlockModifier** and it's children's constructors can take an additional parameter:
* **boolean affectedByDistance** - If true, the modifier's change and potency will be at 100% when directly on it's block and diminishing to 0% at 12 blocks distance. If false, it is at 100% all the time if within the search radius.