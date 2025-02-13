CustomBGM extends the capabilities of the sound engine to support looping sounds with loop points other than the start and end of the sound file. (In pre-2.0.0, it was not added to the sound engine, and instead requires playing the sound through CustomBGM's own sound engine)  

Adding loop points to sounds is actually very straight-forward. All you need to do is take your existing Sounds.json, and for the file entry of the sound, add integer values named "loopStart" (optional, defaults to 0) and "loopEnd" (optional, defaults to the end of the sound file) that supply the start and end _SAMPLES_ of the loop, respectively.  

For example:
```json
{
    "<sound id>": {
        "sounds": [
            { "loopStart":"<start sample>", "loopEnd":"<end sample>", "name":"<sound file>" }
	]
    }
}
```

If you are unaware of how to add or modify sounds using a resourcepack, please check [here](https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack#Adding_new_sounds_or_music)