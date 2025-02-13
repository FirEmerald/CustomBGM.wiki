This is a condition that returns TRUE if the player is within a range from the last position they died. The distance of a point in another dimension is considered to be infinity. Returns false if the player has never died. See [[Common-Values#bounds]].  
The type name is `custombgm:last_death_position`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:last_death_position",
    "distance": <Bounds of Double> //required, represents the range of distance from the death position
}
```
### DataGen:
```java
new SpawnpointCondition(
    <distance> //required, represents the range of distance from the death position
    )
```