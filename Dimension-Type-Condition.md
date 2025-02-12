This is a condition that returns TRUE if the player is in a DimensionType that matches the supplied DimensionTypes. For 2.0.0+, see [[Common-Values#holderset]]  
The type name is `custombgm:dimension_type`

inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)
# 2.0.0+
### JSON:
```json
{
    "type": "custombgm:dimension_type",
    "dimension_type": <the dimension type, as a holder set>
}
```
### DataGen
```java
new DimensionTypeCondition.Builder(Provider)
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
    "type": "custombgm:dimension_type",
    "tags": "a dimension type tag",
    OR
    "tags": [
        "a dimension type tag"
    ], //optional only if "dimensionTypes" is present
    "dimensionTypes": "a dimension type name",
    OR
    "dimensionTypes": [
        "a dimension type name",
    ] //optional only if "tags" is present
}
```
### DataGen:
```java
new DimensionTypeConditionBuilder()
    .addTag("a tag or a tag's name")
    .addTags("a list/array of tags or a tags' names")
    .addDimensionType("a dimension type, dimension type resource key, dimension type holder, or dimension type's name")
    .addDimensionTypes("a list/array of dimension types, dimension type resource keys, dimension type holders, or dimension types' names")
```