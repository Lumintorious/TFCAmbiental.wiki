# Modifiers

## Overview

### Modifiers all inherit from the **BaseModifier** class and come in 4 forms:
* **Environmental Modifiers** - general modifiers only based on the world and the player
* **Item Modifiers** - modifiers checked for every item stack in a player's inventory
* **Block Modifiers** - modifiers based on blocks state around a player in a 24 * 8 * 24 area around the player
* **Tile Entity Modifiers** - modifiers based on the tile entities of blocks around the player

## Base Modifiers
The base constructor for a modifier goes like this:
`public BaseModifier(String name, float change, float potency)`
Parameters:
* **String name** - The name of the modifier, currently only used for debugging. There is a `getDisplayName()` method that returns the translated key `tfc:*name*` so you can put entries in lang if you want. Modifiers with the same name will get combined to use the diminishing returns and capping system present in the config file. Make sure to name modifiers accordingly to use the diminishing returns feature.
* **float change** - The heat change this modifier brings to the table. Can be positive or negative. See the overview table for several change values.
* **float potency** - The potency with which the player's temperature should change. This is added to all of the other values for a total value. See the overview table for several change values.
 
## Environmental Modifiers
To implement such a modifier, you need to access the **TemperatureRegistry** class and use the `ENVIRONMENTAL.add(IEnvironmentalTemperatureProvider)` method.

The provider interface is a functional interface so you can just use `TemperatureRegistry.EVIRONMENTAL.add((player) -> new EnvironmentalModifier(...))`