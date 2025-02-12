The Not condition inverts the value of the supplied condition.  
The type name is `custombgm:not`

inherits all properties from [[Background Music Provider Conditions]]

### JSON:
```json
{
    "type": "custombgm:not",
    "condition": <condition to be inverted>
}
```

### DataGen:
```java
new NotCondition(<condition to be inverted>)
```
