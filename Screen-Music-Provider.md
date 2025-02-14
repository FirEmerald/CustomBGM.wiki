A music provider that simply returns the music the current screen would provide.  

The volume is always 1.  
This provider is only valid in resource packs.  
inherits all properties from [[Built‐In Music Providers]]  
The type name is `custombgm:screen`  
### JSON:
```json
{
    "type": "custombgm:screen"
}
```
### Datagen:
```java
new ScreenMusicProvider.Builder()
    .build()
```