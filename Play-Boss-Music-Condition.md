This is a condition that operates based on if boss music should be playing according to original game logic.
The type name is `custombgm:play_boss_music`

This condition is only valid in resource packs.  
inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:play_boss_music",
    "play_music": <would play boss music> //optional, if false will return TRUE if boss music would NOT play.
}
```

### DataGen:
```java
PlayBossMusicCondition.TRUE //returns TRUE if boss music would play
PlayBossMusicCondition.FALSE //returns TRUE if boss music would not play
PlayBossMusicCondition.of(<would play boss music>)
```