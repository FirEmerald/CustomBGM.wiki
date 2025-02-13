This is a condition that can test for potion effects on the player. See [[Common-Values#bounds]] and [[Common-Values#holderset]]  
The type name is `custombgm:mob_effect`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:mob_effect",
    "effect": <the effect>, //A HolderSet of the potion effect(s) to test
    "amplifier": <int bounds>, //Optional, bounds to match the effect level, defaults to any
    "duration": <int bounds>, //Optional, bounds to match the effect duration, defaults to any
    "ambient": <is ambient>, //Optional, unchecked if not present
    "visible": <is visible> //Optional, unchecked if not present
}
```
### DataGen:
```java
new MobEffectCondition(
    <Effects>, //A HolderSet of the potion effect(s) to test
    <amplifier>, //Bounds to match the effect level
    <duration>, //Bounds to match the effect duration
    <ambient>, //An Optional that checks the value if present
    <visible> //An Optional that checks the value if present
)
```