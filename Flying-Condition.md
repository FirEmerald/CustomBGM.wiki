This is a condition that operates based on if the player is currently flying.
The type name is `custombgm:flying`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:flying",
    "flying": <is flying> //optional, if false will return TRUE if the player is NOT flying.
}
```

### DataGen:
```java
FlyingCondition.TRUE //returns TRUE if the player is flying
FlyingCondition.FALSE //returns TRUE if the player is not flying
FlyingCondition.of(<is flying>)
```