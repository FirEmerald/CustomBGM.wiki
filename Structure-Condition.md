This is a condition that returns TRUE if the player is inside a structure(s). See [[Common-Values#holderset]]  
The type name is `custombgm:structure`

This condition is only valid in data packs.  
inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)

### JSON:
```json
{
    "type": "custombgm:structure",
    "structure": <the structure(s), as a holder set>
}
```
### DataGen
```java
new StructureCondition.Builder(Provider)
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