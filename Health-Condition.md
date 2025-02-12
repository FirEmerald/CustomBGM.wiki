This is a condition that returns TRUE if the player's remaining health is within a certain range. See [[Common-Values#bounds]].  
The type name is `custombgm:health`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:health",
    "health": <Bounds of Double> //required, represents the amount of health remaining
    "scaled": <scale> //optional, if true the player's health will be treated as a fraction of the maximum value, which is normally 20. Defaults to true.
}
```

### DataGen:
```java
new HealthCondition(
    <health>, //required, represents the amount of health remaining
    scaled //optional, if true the player's health will be treated as a fraction of the maximum value, which is normally 20. Defaults to true.
    )
```