This is a condition that always returns FALSE.  
The type name is `custombgm:never` or `custombgm:false`  

inherits all properties from [[Background Music Provider Conditions]]
# 2.0.0+
### JSON:
```json
{
    "type": "custombgm:never"
}
```
### DataGen:
```java
FalseCondition.INSTANCE
```
# Pre-2.0.0
### JSON:
```json
{
    "type": "custombgm:never"
}
```
### DataGen:
```java
new AlwaysConditionBuilder()
```