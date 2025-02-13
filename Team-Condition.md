This is a condition that checks if the Player is on a team(s).  
The type name is `custombgm:team`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:team",
    "team": <team name>
    OR
    "team": [
        <a team name>
    ]
}
```
### DataGen:
```java
new TeamCondition(
    <a Collection or array of team names>
)
```