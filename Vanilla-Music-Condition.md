This is a condition based on the music that would have normally played in vanilla behavior. See [[Common-Values#holderset]]  
The type name is `custombgm:vanilla_bgm`

This condition is only valid in resource packs.  
inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)

### JSON:
```json
{
    "type": "custombgm:vanilla_bgm",
    "music": <the sound(s), as a holder set>
}
```
### DataGen
```java
new VanillaBGMCondition.Builder(Provider)
    .setMusic(<music>)
    .setMusics(<list or array of music>)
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