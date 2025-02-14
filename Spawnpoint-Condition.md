This is a condition that returns TRUE if the player is within a range from their spawn point. The distance of a spawn point in another dimension is considered to be infinity. See [[Common-Values#bounds]].  
The type name is `custombgm:spawnpoint`

This condition may have alternate behavior for resource packs and data packs (needs testing).  
inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:spawnpoint",
    "distance": <Bounds of Double> //required, represents the range of distance from the spawnpoint
}
```
### DataGen:
```java
new SpawnpointCondition(
    <distance> //required, represents the range of distance from the spawnpoint
    )
```