This is a condition that operates based on if the player is currently in-game.
The type name is `custombgm:in_game`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:in_game",
    "in_game": <is in-game> //optional, if false will return TRUE if the player is NOT in-game.
}
```

### DataGen:
```java
InGameCondition.TRUE //returns TRUE if the player is in-game
InGameCondition.FALSE //returns TRUE if the player is not in-game
InGameCondition.of(<is in-game>)
```