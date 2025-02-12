This is a condition that returns TRUE if the player's remaining oxygen is within a certain range. See [[Common-Values#bounds]].  
The type name is `custombgm:breath`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:breath",
    "oxygen": <Bounds of Double> //required, represents the amount of oxygen remaining
    "scaled": <scale> //optional, if true the player's oxygen value will be treated as a fraction of the maximum value, which is normally 300. Defaults to true.
}
```
### DataGen:
```java
new BreathCondition(
    <breath>, //required, represents the amount of oxygen remaining
    scaled //optional, if true the player's oxygen value will be treated as a fraction of the maximum value, which is normally 300. Defaults to true.
    )
```