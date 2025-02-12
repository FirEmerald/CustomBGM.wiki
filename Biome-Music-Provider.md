A music provider that simply returns the music the player's current biome would provide. Does not provide any music when not in-game and should generally be paired with an [[In-Game Condition]].

Inherits the volume from the biome.  
inherits all properties from [[Built‐In Music Providers]]  
The type name is `custombgm:biome`  
### JSON:
```json
{
    "type": "custombgm:biome"
}
```
### Datagen:
```java
new BiomeMusicProvider.Builder()
    .build()
```