In Earth2Java any creature can be set on your preferred biome. Based on the mod loader you are using the procedure can be different

## Forge

In the Forge version of the mod, you can set the spawn biome of any creature by modifying the file `earthtojavamobs-common.toml` in the _config_ folder.
Any entity have a field called **spawnBiomes** that accept a list of strings. Those strings can be a _Biome Identifier_ or a _BiomeDictionary Type_. Both kind of entries can be used together.

#### Biome Identifier
Is a string identifying a registered biome. For vanilla biomes it is in the form of `minecraft:name_of_the_biome`.

**Example**
The following example will set the Rainbow Sheep on Plains, Sunflower Plains, Forest, Wooded Hills and Flower Forest biomes.
```
[entities.rainbowSheep]
		...
		#Biome where entity Spawn
		spawnBiomes = ["minecraft:plains", "minecraft:sunflower_plains", "minecraft:forest", "minecraft:wooded_hills", "minecraft:flower_forest"]
		...
```

#### BiomeDictionary
It define a type for biomes. Using one, or more, of those types will let the creature spawn in any biome, vanilla or modded, marked with that type.
Be carefull when define one of those types as target for a creature, not all are used by vanilla biomes and some of them include The End or Nether.

**Example**
The following config will set the Pink Footed Pig on any biome marked as PLAINS and any biome marked as MOUNTAINS.
```
[entities.pinkFootedPig]
		...
		#Biome where entity Spawn
		spawnBiomes = ["PLAINS", "MOUNTAIN"]
		...
```

***

## Fabric
//TODO