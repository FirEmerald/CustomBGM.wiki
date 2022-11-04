a single sound, list of sounds, or mapping of sounds to weights.  
one will randomly be picked to play when activated.  
The type name is 

inherits all properties from [Background Music Providers](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Providers)

JSON:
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

DataGen:

```java
new BaseMusicProviderBuilder<>()
    .setMusic("an instance of IDistribution<ResourceLocation>")
```