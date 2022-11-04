BaseMusicProviderBuilder is the default, and currently only, implementation of MusicProviderBuilder. It allows you to define a single sound, list of sounds, or mapping of sounds to weights, and will randomly pick one to play when activated.

[properties common to all BGMProvider implementations](https://github.com/FirEmerald/CustomBGM/wiki/Properties-common-to-Music-Providers)

JSON format:
```
{
    music: <the sound to play>
    OR
    music: [
        <a sound to play>
    ]
    OR
    music: {
        <a sound to play>: <float representing the random weight chance>
    }
}
```

DataGen:

```
new BaseMusicProviderBuilder<>()
    .setMusic(<an instance of IDistribution<ResourceLocation>>)
```