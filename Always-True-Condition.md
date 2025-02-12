This is a condition that always returns TRUE.  
The type name is `custombgm:always` or `custombgm:true`  

inherits all properties from [[Background Music Provider Conditions]]
# 2.0.0+
### JSON:
```json
{
    "type": "custombgm:always"
}
```
### DataGen:
```java
TrueCondition.INSTANCE
```
# Pre-2.0.0
### JSON:
```json
{
    "type": "custombgm:always"
}
```
### DataGen:
```java
new AlwaysConditionBuilder()
```