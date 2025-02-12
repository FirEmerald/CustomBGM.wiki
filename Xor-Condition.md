# 2.0.0+
This is a condition that returns TRUE if ONE, and only ONE, of the two conditions it has return TRUE.  
The type name is `custombgm:xor`  

inherits all properties from [[Background Music Provider Conditions]], NOT [[Boolean Logic Conditions]].

### JSON:
```json
{
    "type": "custombgm:xor",
    "conditionA": <first condition>,
    "conditionB": <second condition>
}
```

### DataGen:
```java
new XorCondition(
    <first condition>,
    <second condition>
)
```