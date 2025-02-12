This is a condition that operates based on if the player can see the sky. Actual implementation may vary depending on the dimension.
The type name is `custombgm:sees_sky`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:sees_sky",
    "sees_sky": <sees sky> //optional, if false will return TRUE if the player CANNOT see the sky.
}
```

### DataGen:
```java
SeesSkyCondition.TRUE //returns TRUE if the player can see the sky
SeesSkyCondition.FALSE //returns TRUE if the player cannot see the sky
SeesSkyCondition.of(<sees sky>)
```