This is a condition that operates based on if the player is currently underwater.
The type name is `custombgm:underwater`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:underwater",
    "underwater": <is sprinting> //optional, if false will return TRUE if the player is NOT underwater.
}
```

### DataGen:
```java
UnderwaterCondition.TRUE //returns TRUE if the player is underwater
UnderwaterCondition.FALSE //returns TRUE if the player is not underwater
UnderwaterCondition.of(<is underwater>)
```