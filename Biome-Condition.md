This is a condition that returns TRUE if the player is in a biome that matches ANY of the supplied biome tags or names.
The type name is `custombgm:biome`

inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)

JSON:
```json
{
    "type": "custombgm:biome",
    "tags": "a biome tag",
    OR
    "tags": [
        "a biome tag"
    ], //optional only if "biomes" is present
    "biomes": "a biome name",
    OR
    "biomes": [
        "a biome name",
    ] //optional only if "tags" is present
}
```

DataGen:
```java
new BiomeConditionBuilder()
    .addTag("a tag or a tag's name")
    .addTags("a list/array of tags or a tags' names")
    .addBiome("a biome, biome holder, or biome's name")
    .addBiomes("a list/array of biomes, biome holders, or biomes' names")
```