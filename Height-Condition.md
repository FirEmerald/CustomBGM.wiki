This is a condition that returns TRUE if the player's Y value is within a certain range. See [[Common-Values#bounds]].  
The type name is `custombgm:height`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:height",
    "height": <Bounds of Double> //required, represents the valid Y values
}
```
### DataGen:
```java
new HeightCondition(
    <height>, //required, represents the valid Y values
    )
```