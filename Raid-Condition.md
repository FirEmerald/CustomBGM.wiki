This is a condition that checks for a raid at the player's position. See [[Common-Values#bounds]] and [Raid](https://minecraft.wiki/w/Raid).  
The type name is `custombgm:raid`

This condition is only valid in data packs.  
inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:raid",
    "status": <Raid Status>, //optional, defaults to "ongoing". Valid values are "ongoing", "victory", "loss", or "stopped".
    "wave": <Bounds of Int>, //optional, defaults to any. Represents the valid wave(s) for the raid.
    "level": <Bounds of Int> //optional, defaults to any. Represents the valid level(s) of raid.
}
```
### DataGen:
```java
new RaidCondition(
    <Raid Status>, //Valid raid status
    <wave>, //Valid wave(s) for the raid.
    <level> //Valid level(s) of raid.
    )
```