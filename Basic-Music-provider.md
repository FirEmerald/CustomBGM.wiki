a single sound, list of sounds, or mapping of sounds to weights. (see [Common-Values#music-distribution](https://github.com/FirEmerald/CustomBGM/wiki/Common-Values#music-distribution))   
one will randomly be picked to play when activated.

inherits all properties from [[Background Music Providers]]
The type name is `custombgm:base`  

# 2.0.0+:
### JSON:
```json
{
    "type": "custombgm:base", //required
    "music": <A Music Distribution>
}
```
### Datagen:
```java
new Builder()
    .setMusic(<Music Distribution>) //optional
    .setMusic(
        BGM <music>, //required
        float <weight> //optional
    )
    .build()
```
# Older versions:
### JSON:
```json
{
    "type": "custombgm:base", //optional
    "music": "the sound to play"
    OR
    "music": [
        "a sound to play"
    ]
    OR
    "music": {
        "a sound to play": "float representing the random weight chance"
    }
}
```
### DataGen:
```java
new BaseMusicProviderBuilder<>()
    .setMusic("an instance of IDistribution<ResourceLocation>")
```