Boolean logic conditions perform simple boolean logic on a group of conditions.

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "conditions": [
        <a condition>
    ]
}
```

### DataGen:
```java
<Builder>
    .addCondition(<a condition>)
    .addConditions(<a condition>...)
    .addConditions(<a collection of conditions>)
	.build()
```
    