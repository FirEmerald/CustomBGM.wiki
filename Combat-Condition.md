This is a condition that returns TRUE if the player is combat with a number of entities that matche ANY of the supplied biome tags or names within the specified range. If 2.0.0+, see [[Common-Values#bounds]]  
A player is considered in combat with an entity if the entity is currently targeting the player, OR if the attacking entity is another player AND they have attacked, or been attacked by, this player within a certain number of ticks (configurable in the server config).  
The entity type name for players is `minecraft:player`  
The type name is `custombgm:combat`

This condition is only valid in data packs.  
inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)

# 2.0.0+
### JSON:
```json
{
    "type": "custombgm:combat",
    "entity": <the entity types, as a holder set>, //Optional, not checked if not present
    "count": <Int bounds> //Optional, defaults to at least 1
}
```
### DataGen
```java
new CombatCondition.Builder(Provider)
    .setEntityCount(<int bounds>)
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
    "type": "custombgm:combat",
    "tags": "an entity tag",
    OR
    "tags": [
        "an entity tag"
    ], //optional only if "entities" is present
    "entities": "an entity type name",
    OR
    "entities": [
        "an entity type name",
    ], //optional only if "tags" is present
    "minEntities": "the minimum number of entities that must be in combat, as an int.", // optional, default is 1
    "maxEntities": "the maximum number of entities that can be in combat, as an int." // optional, default is Integer.MAX_VALUE
}
```
### DataGen:
```java
new CombatConditionBuilder()
    .addTag("a tag or a tag's name")
    .addTags("a list/array of tags or a tags' names")
    .addEntity("an EntityType or EntityType's name")
    .addEntities("a list/array of EntityTypes or EntityTypes' names")
    .setMinEntities("the minimum number of entities that must be in combat, as an int.") // optional, default is 1
    .setMaxEntities("the maximum number of entities that can be in combat, as an int.") // optional, default is Integer.MAX_VALUE
```