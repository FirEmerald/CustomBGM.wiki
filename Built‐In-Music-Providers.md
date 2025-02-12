# 2.0.0+ ONLY
There exists a number of music providers that get their music distributions from in-game sources, such as biomes or screens. These all share a common format.  
inherits all properties from [Background Music Providers](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Providers) except volume.  
The types are:  
- `custombgm:biome`, which gets the music and volume from the player's current Biome. Is not considered when not in-game.  
- `custombgm:screen`, which gets the music from the current screen. The volume is always 1.  
- `custombgm:vanilla`, which uses the music and volume from what the vanilla BGM engine would normally set it as.  

### JSON
```json
{
    "loop": <Loop Type> //optional, defaults to FALSE
    "weight": <weight> //optional, defaults to 1
}
```
### Datagen:
```java
new Builder()
    .setLoop(<Loop Type>) //optional
    .setWeight(<weight>) //optional
    .build()
```