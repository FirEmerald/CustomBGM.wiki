This is a condition that operates based on if the player is currently sprinting.
The type name is `custombgm:sprinting`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:sprinting",
    "sprinting": <is sprinting> //optional, if false will return TRUE if the player is NOT sprinting.
}
```

### DataGen:
```java
SprintingCondition.TRUE //returns TRUE if the player is sprinting
SprintingCondition.FALSE //returns TRUE if the player is not sprinting
SprintingCondition.of(<is sprinting>)
```