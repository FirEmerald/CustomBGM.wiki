This is a condition that checks the player's equipped items. Items are checked using ItemPredicate instances, which are too complex to be detailed in this wiki. Just know they are the same as what is used in [advancements](https://minecraft.wiki/w/Advancement_definition#Criteria).  
The type name is `custombgm:equipment`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:equipment",
    "head": <helmet predicate>, //optional
    "chest": <chestplate predicate>, //optional
    "legs": <leggings predicate>, //optional
    "feet": <boots predicate>, //optional
    "mainhand": <main hand held item predicate>, //optional
    "offhand": <offhand held item predicate>, //optional
}
```
### DataGen:
```java
new Builder.builder()
    .head(<helmet predicate>)
    .chest(<chestplate predicate>)
    .legs(<leggings predicate>)
    .feet(<boots predicate>)
    .mainhand(<main hand held item predicate>)
    .offhand(<offhand held item predicate>)
    .build()
```