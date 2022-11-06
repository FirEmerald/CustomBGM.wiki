This is a condition that returns TRUE if the player is in a level (dimension) that matches ANY of the supplied dimension names.  
The type name is `custombgm:dimension`

inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)

JSON:
```json
{
    "type": "custombgm:dimension",
    "dimensions": "a dimension name",
    OR
    "dimensions": [
        "a dimension name"
    ]
}
```

DataGen:
```java
new DimensionConditionBuilder()
    .addDimension("a level, level resource key, or level name")
    .addDimension("a list/array of levels, level resource keys, or levels' names")
```