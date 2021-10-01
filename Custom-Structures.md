Worldshape can generate your new ruins, dungeons, villages or other points of interest in any worlds you create.  
<br>

In order to register a structure, create a `<structure name>.json` file in the `worldshape/structure_spawners` folder.  
The content of this file is as follows:

```java
{
    "template": { ... },        // required
    "placement": { ... },       // required

    "averageSpacing": integer,  // required
    "minimumSpacing": integer,  // optional, defaults to (averageSpacing / 2)
    "seed": integer,            // optional, defaults to random number
    "avoidOthers": bool,        // optional, defaults to (true if placement is set to avoid villages)
    
    "biomes": [ ... ],          // optional, defaults to empty array
    "dimensions": [ ... ]       // optional, defaults to empty array
}
```
* **`averageSpacing`** denotes the average horizontal distance (in chunks) between every attempts of generating this structure.
* **`minimumSpacing`** marks the lower boundary of the possible distance (in chunks) between two structures of this type. 
* **`seed`** is cryptographic salt for the placement algorithm. Structure types with equal spacing and equal seeds will always target the same set of chunks to generate in.
* **`avoidOthers`** unlocks additional checks in the placement algorithm where before spawning, a structure checks all other structure types with `avoidOthers` set to true and only generates when none of the prior ones did.  
Note that if the placement type is `cave`, the structure only checks for other `cave` structure types.
* **`biomes`** will create a biome filter. Add biome ids or categories prefixed with a `#`. Your structure now only spawns in these biomes.  
`[ "minecraft:desert", "#forest", "#beach" ]` matches the desert biome and any biomes categorised as either forest or beach.
* **`dimesions`** will create a dimension filter. Your structure now only spawns in these dimensions.  
`[ "minecraft:overworld", "minecraft:the_end" ]` matches the overworld and end dimension.
<br>

The `template` section:
```java
    "template": {
        "type": string,           // required, allows "single" and "pool"
        "id": string,             // required
        
                                  // relevant if type is single
        "followTerrain": bool     // optional, defaults to false
    }
```
* **`id`** tells the location of the structure in loaded datapacks. Format is `namespace:path`
* **`type`** chooses a way to load the actual structure when a suitable place is found.
  * **`single`** will look for a template .nbt file at `worldshape/data/<namespace>/structures/<path>.nbt`, or for structures with matching resource location in any other datapacks currently loaded.  You can use [Structure Blocks](https://minecraft.fandom.com/wiki/Structure_Block) or the [Create mod](https://www.curseforge.com/minecraft/mc-mods/create) to make .nbt files from things you built in-world.  
`id: "my_pack:houses/wooden"` would refer to the file `worldshape/data/my_pack/structures/houses/wooden.nbt`

  * **`pool`** will spawn from a template pool .json file at `worldshape/data/<namespace>/worldgen/template_pool/<path>.nbt`, or from pools with matching resource location in any other datapacks currently loaded. These pools are the same as the ones [Jigsaw Blocks](https://minecraft.fandom.com/wiki/Jigsaw_Block) use to spawn structure clusters.  
`id: "my_pack:random_house"` would refer to the file `worldshape/data/my_pack/worldgen/template_pool/random_house.json`
* **`followTerrain`** causes a template to 'collapse' onto the terrain, like for instance a path would. Only relevant for **single** templates, as a template pool gives you this option within its own .json structure.
<br>

The `placement` section:
```java
    "placement": {
        "type": string,            // required, allows "surface", "nether", "cave" and "underground"
        "minY": integer,           // optional, defaults to 0
        "maxY": integer,           // optional, defaults to 256
        "offset": integer,         // optional, defaults to 0
        "terraform": integer,      // optional, disabled if missing
        "fluidSurface": bool,      // optional, defaults to false

                                   // relevant if type is cave or nether
        "ceiling": bool,           // optional, defaults to false
        "pickHighest": bool,       // optional, defaults to false
        "minSpace": integer,       // optional, defaults to 1

                                   // relevant if type is underground
        "surfaceMargin": integer,  // optional, defaults to 0
    }
```

<br><br>

### Appendix
* **All Vanilla Dimension ids:**
```java
    "dimensions": [
        "minecraft:overworld", 
        "minecraft:the_nether", 
        "minecraft:the_end"
    ]
```

* **All available Biome Categories:**
```java
    "biomes": [
        "#none",
        "#taiga",
        "#extreme_hills",
        "#jungle",
        "#mesa",
        "#plains",
        "#savanna",
        "#icy",
        "#beach",
        "#forest",
        "#ocean",
        "#desert",
        "#river",
        "#swamp",
        "#mushroom",
        "#nether",
        "#the_end"
    ]
```