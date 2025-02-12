This is a condition that checks the player's inventory. Items are checked using SlotRanges and ItemPredicate instances, which are too complex to be detailed in this wiki. Just know they are the same as what is used in [advancements](https://minecraft.wiki/w/Advancement_definition#Criteria).  
The type name is `custombgm:slots`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:slots",
    "slots": {
        <slot range>: <item predicate>
    }
}
```
### DataGen:
```java
new SlotsCondition(
    Map<SlotRange, ItemPredicate> //the slots and predicates in a map.
    )
```