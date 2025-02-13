# 2.0.0+ ONLY
When creating music providers for CustomBGM, there are some commonly used value types. Here for your convenience is what they are and how to use them:
## Loop Type  
An enum the controls how music may behave. Possible values are:
- TRUE
-- The music loops as normal with the sound engine
- FALSE
-- The music does not loop. When it ends a new music track is picked. The new music may or may not be the same music.
- SHUFFLE
-- The music loops by re-playing the existing sound event. This is mainly useful for music that is a sound comprised of randomly selected sounds.
## Music Distribution  
A weighted distribution of sounds from which a music can be picked at random. These can be quite complex but will essentially boil down to a weighted list of sound-looptype pairs. They have the following formats:
### JSON:
the loop type defaults to TRUE for the root entry, and weight values are multiplied by the containing distribution's value. All fields should be considered optional, and all weights are float values.
```json
"<sound name>" //A sound entry who's loop type is the default and weight is 1.0.
OR
[
    "<sound name>" //A sound entry who's loop type is the default and weight is 1.0.
]
OR
{
    "loop": "<Loop type>",
    "weight": "<weight>",
    "music": "<music distribution>",
    "<sound name>": "<Loop Type>",
    "<sound name>": "<weight>",
    "<sound name>": {
        "loop": "<Loop type>",
        "weight": "<weight>",
    }
}
```
### Java:
```java
new BGMDistributionBuilder(
        String <default namespace>, //optional unless adding sound entries without providing a namespace
        LoopType <default loop type>, //optional, defaults to TRUE
        float <default weight>, //optional, defaults to 1.0
    )
    .setNamespace(
        String <default namespace>
    ) //optional
    .setLooped(
        LoopType <default loop type>
    ) //optional
    .setWeight(
        float <default weight>
    ) //optional
    .add(
        var <sound>, //may be a string (which uses the currently set namespace), two strings (namespace and path, respectively), SoundEvent, Supplier<SoundEvent>, ResourceKey<SoundEvent>, Holder<SoundEvent>, Music, MusicInfo, or ResourceLocation
        LoopType <Loop Type>, //optional
        float <weight> //optional
    ) //optional
    .add(
        BGM <bgm>, //a BGM instance - a class that simply contains both <sound> and <loop type> as detailed above
        float <weight> //optional
    ) //optional
    .build()
```
## Bounds  
A simple pair of minimum and maximum that can be used to test if a value is with a range. Comes in ints, longs, floats, or doubles, depending on the context.
### JSON:
```json
{
    "min": <minimum> //optional, inclusive. Defaults to the minimum possible value.
    "max": <maximum> //optional, inclusive. Defaults to the maximum possible value.
}
```
### Java:
there exists a number of constructors with generally self-explanatory names, so I will not be listing them here.
## HolderSet
A value or set of values from a registry. I will not go into detail about them here, but [here](https://forge.gemwire.uk/wiki/Holders)'s a good resource to start with