This is a condition that returns TRUE if the regional difficulty is within a certain range. See [Regional Difficulty](https://minecraft.wiki/w/Difficulty#Regional_difficulty).  
The type name is `custombgm:regional_difficulty`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:regional_difficulty",
    "difficulty": <Bounds of Float>
    "clamped": <clamped> //optional, default false, if true uses the Clamped regional difficulty (AKA special modifier) instead of the normal regional difficulty
}
```
### DataGen:
```java
new RegionalDifficultyCondition(
    difficulty, //required, represents the amount of oxygen remaining
    clamped //optional, default false, if true uses the Clamped regional difficulty (AKA special modifier) instead of the normal regional difficulty
    )
```