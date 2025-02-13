This is a condition that returns TRUE if the player's scale is within a certain range. See [[Common-Values#bounds]].  
The type name is `custombgm:scale`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:scale",
    "scale": <Bounds of Float> //required
}
```
### DataGen:
```java
new ScaleCondition(<scale>)
```