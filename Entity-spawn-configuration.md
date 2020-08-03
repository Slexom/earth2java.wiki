In Earth2Java any creature can be set on your preferred biome. Based on the mod loader you are using the procedure can be different

## Add biomes to entity spawn
### Forge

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

##### Builtin values

`HOT` `COLD` `SPARSE` `DENSE` `WET` `DRY` `SAVANNA` `CONIFEROUS` `JUNGLE` `SPOOKY` `DEAD` `LUSH` `MUSHROOM` `MAGICAL` `RARE` `PLATEAU` `MODIFIED` `OCEAN` `RIVER` `WATER` `MESA` `FOREST` `PLAINS` `MOUNTAIN` `HILLS` `SWAMP` `SANDY` `SNOWY` `WASTELAND` `BEACH` `VOID` `OVERWORLD` `NETHER` `END`

***

### Fabric

In the Fabric version of the mod, you can set the spawn biome of any creature by modifying the file `earthtojavamobs.json` in the _config_ folder. Any entity object have a field called spawnBiomes that accept a list of strings. Those strings can be a Biome Identifier or a Biome Category. Both kind of entries can be used together.

#### Biome Identifier
Is a string identifying a registered biome. For vanilla biomes it is in the form of `minecraft:name_of_the_biome`.

**Example**

The following example will set the Rainbow Sheep on Plains, Sunflower Plains, Forest, Wooded Hills and Flower Forest biomes.
```
"rainbowSheep": {
    ...
    "spawnBiomes": [
      "minecraft:plains",
      "minecraft:sunflower_plains",
      "minecraft:forest",
      "minecraft:wooded_hills",
      "minecraft:flower_forest"
    ]
  },
```

#### Biome Category
It define a cateogry for biomes. Using one, or more, of those types will let the creature spawn in any biome, vanilla or modded, marked with that category.

**Example**

The following config will set the Pink Footed Pig on any biome marked as PLAINS.
```
"pinkFootedPig": {
    ...
    "spawnBiomes": [
      "plains"
    ]
  },
```

##### Builtin values

`taiga` `extreme_hills` `jungle` `mesa` `plains` `savanna` `icy` `the_end` `beach` `forest` `ocean` `desert` `river` `swamp` `mushroom` `nether` 

## Blacklist a biome 

_Only Fabric version currently support this feature, Forge version will receive it on the next update and this warning will be removed_

Using Biome Category or BiomeDictionary could have the creature to spawn on an unwanted biome. To avoid this you can blacklist the biome for that crature by adding an exclamation mark `!` before the biome dientifier.

**Example**

The following config will set the Pink Footed Pig on any biome marked as PLAINS, FOREST, except the Flower Forest.
```
"pinkFootedPig": {
    ...
    "spawnBiomes": [
      "plains",
      "forest",
      "!minecraft:flower_forest
    ]
  },
```