This is a condition that returns TRUE if the player is inside a fluid. May utilize StatePropertiesPredicates, which are too complex to be document in this wiki. Also see [[Common-Values#holderset]]  
The type name is `custombgm:in_fluid`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:in_fluid",
    "fluids": <the fluid types, as a holder set>, //optional, if not present the condition matches any fluid
    "state": <state properties> //optional, an instance of StatePropertiesPredicate. If not present, the state does not matter.
}
```
### DataGen:
```java
new InFluidCondition.Builder()
    .of(<a fluid, or a holder set>) //optional, if not present the condition matches any fluid
    .setProperties(<state properties predicate>) //optional, if not present, the state does not matter.
    .build()
```