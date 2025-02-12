This is a condition that operates based on if the player is currently swimming.
The type name is `custombgm:swimming`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:swimming",
    "swimming": <is swimming> //optional, if false will return TRUE if the player is NOT swimming.
}
```

### DataGen:
```java
SwimmingCondition.TRUE //returns TRUE if the player is swimming
SwimmingCondition.FALSE //returns TRUE if the player is not swimming
SwimmingCondition.of(<is swimming>)
```