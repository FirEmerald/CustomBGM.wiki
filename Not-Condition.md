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
<condition to be inverted>.simpleNot() (Recommended as some conditions will return a more optimized inverted value, but will not respect certain uncommon conditions such as player-based conditions returning false when not in-game, I.E. they will still return false when a true inversion would return true)
<condition to be inverted>.not() (Recommended when simpleNot() is not appropriate, as some conditions will still return a more optimized inverted value)
OR
new NotCondition(<condition to be inverted>)
```
