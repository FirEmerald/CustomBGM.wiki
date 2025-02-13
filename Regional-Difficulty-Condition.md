This is a condition that returns TRUE if the regional difficulty is within a certain range. See [Regional Difficulty](https://minecraft.wiki/w/Difficulty#Regional_difficulty).  
The type name is `custombgm:regional_difficulty`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:regional_difficulty",
    "difficulty": <Bounds of Float> //required, represents the amount of oxygen remaining
    "clamped": <clamped> //optional, if true uses the Clamped regional difficulty (AKA special modifier) instead of the normal regional difficulty
}
```
### DataGen:
```java
new BreathCondition(
    <breath>, //required, represents the amount of oxygen remaining
    scaled //optional, if true the player's oxygen value will be treated as a fraction of the maximum value, which is normally 300. Defaults to true.
    )
```