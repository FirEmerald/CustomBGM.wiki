This is a condition that returns TRUE if the player is within a bounding shape, as available in the BGM, Entity Tester, or Boss Spawner blocks. There is currently no wiki documentation for bounding shapes, as they belong to FECore and not CustomBGM.  
The type name is `custombgm:in_shape`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:in_shape",
    "shape": <bounding shape>
}
```
### DataGen:
```java
new InShapeCondition(<bounding shape>)
```