This is a condition that returns TRUE if the player is in a biome that matches ANY of the supplied biomes. For 2.0.0+, see [[Common-Values#holderset]]  
The type name is `custombgm:biome`  

inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)
# 2.0.0+
### JSON:
```json
{
    "type": "custombgm:biome",
    "biome": <the biome, as a holder set>
}
```
### DataGen
```java
new BiomeCondition.Builder(Provider)
    .setHolder(<holder>)
    .setHolders(<list or array of holders>)
    .setTag(<tag>)
    .setTags(<list or array of tags>)
    .setKey(<resource key>)
    .setKey(<list or array of resource keys>)
    .setKey(<resource key>)
    .setKey(<list or array of resource keys>)
    .setHolderSet(<list or array of holder set>)
    .setHolderSet(<holder set>)
    .build()
```
# Pre-2.0.0
### JSON:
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
### DataGen:
```java
new BiomeConditionBuilder()
    .addTag("a tag or a tag's name")
    .addTags("a list/array of tags or a tags' names")
    .addBiome("a biome, biome holder, or biome's name")
    .addBiomes("a list/array of biomes, biome holders, or biomes' names")
```