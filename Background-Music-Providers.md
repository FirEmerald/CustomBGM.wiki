As a rule, all implementations of BGMProvider support a loading condition (like recipes do), an activation condition, and a priority.

JSON format:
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

DataGen:
```java
new MusicProviderBuilder()
    .addLoadingCondition("JsonObject that represents a loading condition. AFAIK there's no datagen support for those so you'll need to construct one raw") // optional
    .setCondition("a provider condition builder")
    .setPriority("the priority as an int") // optional, default 0
```