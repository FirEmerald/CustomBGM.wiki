# 2.0.0+
This is a condition that returns TRUE if BOTH or NEITHER of the two conditions it has return TRUE.  
The type name is `custombgm:xnor`  

inherits all properties from [[Background Music Provider Conditions]], NOT [[Boolean Logic Conditions]].

### JSON:
```json
{
    "type": "custombgm:xnor",
    "conditionA": <first condition>,
    "conditionB": <second condition>
}
```

### DataGen:
```java
new XnorCondition(
    <first condition>,
    <second condition>
)
```