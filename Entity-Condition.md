This is a condition that checks the player using an EntityPredicate, as seen in vanilla Advancement criteria. See [Advancement Definition Criteria](https://minecraft.wiki/w/Advancement_definition#Criteria), 
The type name is `custombgm:entity_predicate`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:entity_predicate",
    "predicate": <the entity predicate>
}
```
### DataGen:
```java
new EntityCondition(<the entity predicate>)
```