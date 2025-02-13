This represents a volume that is a constant float.  
You should never use this - instead, directly use a float value for the volume.  
This only exists to simplify the code portion of volume control.  
The type name is `custombgm:constant`  
# JSON
```json
{
    "type": "custombgm:constant",
    "volume": <volume>
}
```
# Datagen
```java
new ConstantVolume(<volume>)
```