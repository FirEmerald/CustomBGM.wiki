Background Music Providers are JSON files, found inside `data/<namespace>/custom_bgm` (for datapack AKA server-side providers) and `assets/<namespace>/custom_bgm` (for resourcepack AKA client-side providers), that tell the BGM engine what music to play and when.  

As a rule, all implementations of BGMProvider support a [loading condition](https://docs.neoforged.net/docs/resources/server/conditions/), an [activation condition](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Conditions), and a priority.  
Some implementations will also have a [volume](https://github.com/FirEmerald/CustomBGM/wiki/Background-Music-Provider-Volumes) option.  

# 2.0.0+:
### JSON:
```json
{
    "type": "<the type's name>", //required
    "conditions": [
        // a loading condition. if any of them return false, the music provider will not be loaded. useful if you want to add music to/for other mods.
    ], //optional
    "condition": "<a provider condition definition>", // required
    "priority": "<the priority, as an int. higher priorities take precedence. Providers of equal priority will have their musics merged, preserving weights. Also applies compared to BGM and Boss Spawner blocks/minecarts>" // optional, default is 0
    "volume": <either a float value, or a Provider Volume definition. Not supported by some implementations."> //optional, default is 1
}
```
### Datagen (inside MusicProviderProvider.generate(Provider, TriConsumer)):
```java
register.accept(
    "<provider name>", 
    <A list of loader conditions>, 
    <builder_instance>
        .setCondition(<a provider condition>) //optional
        .setPriority(<priority>) //optional
        .setVolume(<volume>) //optional, not supported by some implementations
        .build()
);
```
# Pre-2.0.0:
### JSON:
```json
{
    "type": "the type's name", // optional, default is custombgm:base
    "condtions": [
        // a loading condition. if any of them return false, the music provider will not be loaded. useful if you want to add music to other mods.
    ], // optional
    "condition": "a provider condition definition", // required
    "priority": "the priority, as an int. higher priorities take precedence. Also applies compared to BGM and Boss Spawner blocks/minecarts" // optional, default is 0
}
```
### DataGen:
```java
new MusicProviderBuilder()
    .addLoadingCondition("JsonObject that represents a loading condition. AFAIK there's no datagen support for those so you'll need to construct one raw") // optional
    .setCondition("a provider condition builder")
    .setPriority("the priority as an int") // optional, default 0
```