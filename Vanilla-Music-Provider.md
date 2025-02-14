A music provider that simply returns the music that the normal BGM logic would play. Please note this will NOT have identical behavior; The vanilla BGM engine provides a number of ticks between tracks playing and allows for tracks to not immediately end other tracks.  

This provider is only valid in resource packs.  
Inherits the volume from the normal BGM logic.  
inherits all properties from [[Built‐In Music Providers]]  
The type name is `custombgm:vanilla`  
### JSON:
```json
{
    "type": "custombgm:vanilla"
}
```
### Datagen:
```java
new VanillaMusicProvider.Builder()
    .build()
```