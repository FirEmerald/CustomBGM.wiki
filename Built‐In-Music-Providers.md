# 2.0.0+ ONLY
There exists a number of music providers that get their music distributions from in-game sources, such as biomes or screens. These all share a common format.  
inherits all properties from [[Background Music Providers]] except volume.   

### JSON
```json
{
    "loop": <Loop Type> //optional, defaults to FALSE
    "weight": <weight> //optional, defaults to 1
}
```
### Datagen:
```java
<builder instance>
    .setLoop(<Loop Type>) //optional
    .setWeight(<weight>) //optional
    .build()
```