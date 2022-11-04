the Not condition inverts the value of the supplied condition.  
The type name is `custombgm:not`

inherits all properties from [Background Music Provider Conditions](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions)

JSON:
```json
{
    "type": "custombgm:not",
    "condition": "the condition that will be inverted"
}
```

DataGen:
```java
new NotCondition("the condition that will be inverted")
OR
"the condition that will be inverted".not()
```
