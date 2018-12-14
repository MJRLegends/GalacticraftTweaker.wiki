## Remove a Recipe from the Circuit Fabricator
`mods.GalacticraftTweaker.removeCircuitFabricatorRecipe(IItemStack output)` 

**Make sure to put output amount for recipes that create multiple for example** `mods.GalacticraftTweaker.removeCircuitFabricatorRecipe(<galacticraftcore:basic_item:13> * 3);`

**Example Script:** `mods.GalacticraftTweaker.removeCircuitFabricatorRecipe(<galacticraftcore:basic_item:14>);`

## Add a Recipe for the Circuit Fabricator
`mods.GalacticraftTweaker.addCircuitFabricatorRecipe(IItemStack output, IItemStack input1, IItemStack input2, IItemStack input3, IItemStack input4, IItemStack input5)`

**Example Script:** `mods.GalacticraftTweaker.addCircuitFabricatorRecipe(<galacticraftcore:basic_item:14>, <minecraft:emerald>, <galacticraftcore:basic_item:2>, <galacticraftcore:basic_item:2>, <minecraft:redstone>, <minecraft:repeater>);`

## Remove a Recipe from the Compressor
`mods.GalacticraftTweaker.removeCompressorRecipe(IItemStack output)` 

**Make sure to put output amount for recipes that create multiple for example** `mods.GalacticraftTweaker.removeCompressorRecipe(<galacticraftcore:heavy_plating> * 2);`

**Example Script:** `mods.GalacticraftTweaker.removeCompressorRecipe(<galacticraftcore:basic_item:6>);`

## Add a Shapeless Recipe for the Compressor
`mods.GalacticraftTweaker.addCompressorShapelessRecipe(IItemStack output, @Optional IItemStack input1, @Optional IItemStack input2, @Optional IItemStack input3, @Optional IItemStack input4, @Optional IItemStack input5, @Optional IItemStack input6, @Optional IItemStack input7, @Optional IItemStack input8, @Optional IItemStack input9)`

**Example Script:** `mods.GalacticraftTweaker.addCompressorShapelessRecipe(<galacticraftcore:basic_item:14>,<minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>);`


## Change Space station recipe
`mods.GalacticraftTweaker.modifySpaceStationRecipe(int spaceStstionID, @Optional IItemStack input1, @Optional IItemStack input2, @Optional IItemStack input3, @Optional IItemStack input4, @Optional IItemStack input5)`

**Example Script:** `mods.GalacticraftTweaker.modifySpaceStationRecipe(-27, <galacticraftcore:basic_item:14> *12,<minecraft:emerald> * 64, null, null, null);`


## Remove a Tier 1 Rocket recipe from NASA workbench
`mods.GalacticraftTweaker.removeNASATier1RocketRecipe()` 

## Remove a Tier 2 Rocket recipe from NASA workbench
`mods.GalacticraftTweaker.removeNASATier2RocketRecipe()` 

## Remove a Tier 3 Rocket recipe from NASA workbench
`mods.GalacticraftTweaker.removeNASATier3RocketRecipe()` 


## Add a Recipe for the Tier 1/2/3 Rocket (This add all 3 chest types for you)
`mods.GalacticraftTweaker.addNASATieredRocketRecipe(int tier, IItemStack[] inputs)`

**Example Scripts:** `mods.GalacticraftTweaker.addNASATieredRocketRecipe(1, [<minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>, 
<minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>, <minecraft:cobblestone>]);`

`mods.GalacticraftTweaker.addNASATieredRocketRecipe(2, [<minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, 
<minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, 
<minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>, <minecraft:emerald>]);`

`mods.GalacticraftTweaker.addNASATieredRocketRecipe(3, [<minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, 
<minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, 
<minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>, <minecraft:diamond>]);`

## Add Dungeon Loot to Treasure Chests in planets dungeons
`mods.GalacticraftTweaker.addDungeonLoot(int tier, IItemStack)` 

Value Tier values
1 - Moon
2 - Mars
3 - Asteroids 

**Example Script:** `mods.GalacticraftTweaker.addDungeonLoot(0, <minecraft:diamond>)`