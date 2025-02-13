This is a condition that returns TRUE if the current difficulty matches the one specified in this condition.  
The type name is `custombgm:difficulty`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:difficulty",
    "difficulty": <the difficulty>, //normally, values are peaceful, easy, normal, or hard
    "is_difficulty": <is this difficulty> //optional, default true. If false, returns TRUE if the difficulty does NOT match.
}
```
### DataGen:
```java
DifficultyCondition.of(
    <difficulty> //required
    <is this difficulty> //optional, default true. If false, returns TRUE if the difficulty does NOT match.
)
```