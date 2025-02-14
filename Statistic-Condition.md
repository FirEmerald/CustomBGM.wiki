This is a condition that returns TRUE if the player's stat values are within the supplied bounds for ALL of the respective stats. See [Statistics on the Minecraft Wiki](https://minecraft.wiki/w/Statistics) for more information.  
The type name is `custombgm:stats`

This condition is only valid in data packs.  
inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:stats",
    "stats": {
        <stat type>: {
            <stat name>: <bounds of int>
        }
    }
}
```
### DataGen:
```java
new StatisticCondition.Builder()
    .addStat(<stat>, <bounds>)
    .addStats(Map<stat, bounds>)
    .build()
```