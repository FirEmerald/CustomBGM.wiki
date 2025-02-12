This is a condition that returns TRUE if, and only if, ALL of the conditions it has return FALSE.  
The type name is `custombgm:nor`  

inherits all properties from [[Boolean Logic Conditions]]

### JSON:
```json
{
    "type": "custombgm:nor"
}
```

### DataGen:
```java
new NorCondition.Builder()
	.build()
```