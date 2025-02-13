This is a condition that checks against the current rain level, thunder level, and/or the precipitation the player's position would recieve. See [[Common-Values#bounds]].  
The type name is `custombgm:weather`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:weather",
    "rain_level": <Bounds of Float>, //optional, represents the current rain level.
    "thunder_level": <Bounds of Float> //optional, represents the current thunder level. Can be non-zero even when it is not raining!
    "precipitation_type": <precipitation type> //optional, represents the precipitation that CAN occur where the player is standing. Does not take into account whether it is actually raining or snowing!
```
### DataGen:
```java
new RainLevelCondition(
    <rain level>, //represents the current rain level.
    <thunder level>, //represents the current thunder level. Can be non-zero even when it is not raining!
    <precipitation type> //represents the precipitation that CAN occur where the player is standing. Does not take into account whether it is actually raining or snowing!
    )
```