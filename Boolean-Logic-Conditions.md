the boolean logic conditions perform simple logic (and, or, nand, or nor) on a group of conditions.

inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)

JSON:
```json
{
    "conditions": [
        "a condition"
    ]
}
```

DataGen:
```java
new CompoundConditionBuilder<>()
    .addCondition("a condition")
    //and/or
    .addConditions("a condition", "another condition...")
```
    