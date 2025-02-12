This is a condition that operates based on if the player is currently crouching.
The type name is `custombgm:crouching`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:crouching",
    "crouching": <is crouching> //optional, if false will return TRUE if the player is NOT crouching.
}
```

### DataGen:
```java
CrouchingCondition.TRUE //returns TRUE if the player is crouching
CrouchingCondition.FALSE //returns TRUE if the player is not crouching
CrouchingCondition.of(<is crouching>)
```