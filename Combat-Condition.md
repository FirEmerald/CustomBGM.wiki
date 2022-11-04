This is a condition that returns TRUE if the player is combat with a number of entities that matche ANY of the supplied biome tags or names within the specified range.  
A player is considered in combat with an entity if the entity is currently targeting the player.
The type name is `custombgm:combat`

inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)

JSON:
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

DataGen:
```java
new CombatConditionBuilder()
    .addTag("a tag or a tag's name")
    .addTags("a list/array of tags or a tags' names")
    .addEntity("an EntityType or EntityType's name")
    .addEntities("a list/array of EntityTypes or EntityTypes' names")
    .setMinEntities("the minimum number of entities that must be in combat, as an int.") // optional, default is 1
    .setMaxEntities("the maximum number of entities that can be in combat, as an int.") // optional, default is Integer.MAX_VALUE
```