This is a condition that operates based on if the player is currently on fire.
The type name is `custombgm:on_fire`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:on_fire",
    "on_fire": <is on fire> //optional, if false will return TRUE if the player is NOT on fire.
}
```

### DataGen:
```java
OnFireCondition.TRUE //returns TRUE if the player is flying
OnFireCondition.FALSE //returns TRUE if the player is not flying
OnFireCondition.of(<is on fire>)
```