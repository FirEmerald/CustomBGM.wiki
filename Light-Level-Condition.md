This is a condition that returns TRUE if the light levels at the player's position match the given bounds. See [[Common-Values#bounds]].  
The type name is `custombgm:light_level`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:light_level",
    "levels": {
        <light layer>: <bounds> //normally, the valid light layer names are "sky" and "block"
    }
}
```
### DataGen:
```java
new LightLevelCondition.Builder()
    .addLevel(<light layer>, <bounds>)
    .addLevels(Map<light layer, bounds>)
    .build()
```