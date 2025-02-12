This is a condition that returns TRUE if the player's Game Mode matches the one specified in this condition.  
The type name is `custombgm:game_mode`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:game_mode",
    "mode": <the game mode>, //normally, values are survival, creative, adventure, or spectator
    "is_mode": <is this mode> //optional, default true. If false, returns TRUE if the game mode does NOT match.
}
```
### DataGen:
```java
GameModeCondition.of(
    <game mode> //required
    <is type> //optional, default true. If false, returns TRUE if the game mode does NOT match.
)
```