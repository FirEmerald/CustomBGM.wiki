This is a condition that returns TRUE if the current time is within a range. See [[Common-Values#bounds]] and [Time on the Minecraft Wiki](https://minecraft.wiki/w/Commands/time).  
The type name is `custombgm:time`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:time",
    "time": <Bounds of Long>, //required, represents the number of ticks elapsed
    "ofDay": <as time of day>, //optional, default true. If true the time is treated as periods of 24000 ticks (20 minutes) to match up with a default minecraft day
    "ofGame": <gametime instead of daytime> //optional, default false. If true, uses the game time instead of the daytime. Generally, "ofDay" should be false when this is true. 
}
```
### DataGen:
```java
new TimeCondition(
    <time range>, //required, represents the number of ticks elapsed
    //the following two must be either omitted or included together.
    <as time of day>, // If true the time is treated as periods of 24000 ticks (20 minutes) to match up with a default minecraft day
    <gametime instead of daytime> //If true, uses the game time instead of the daytime. generally, "ofDay" should be false when this is true.
    )
```