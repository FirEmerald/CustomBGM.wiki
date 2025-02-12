This is a condition that returns TRUE if ANY of the conditions it has return TRUE.  
The type name is `custombgm:or`  

inherits all properties from [[Boolean Logic Conditions]]

### JSON:
```json
{
    "type": "custombgm:or"
}
```

### DataGen:
```java
new OrCondition.Builder()
	.build()
```