## Registering
To make the API aware of your custom fire you need to register it.  
It's **very important** to register your fire inside your mod constructor.  
Let's break down in small steps how it's done:
1. Creating a `Fire`:  
   A `Fire` instance is nothing more than a representation of your fire within the API. You need to register one to make the API aware of your fire and handle its behaviors.
2. Getting a `FireBuilder`:  
   To create a `Fire` instance you need a `FireBuilder`. To get one simply call `FireManager.fireBuilder()`.
3. Tweaking the `Fire`:  
   Only 2 properties are **required**: your Mod Id and your [Fire Id](https://github.com/Nyphet/soul-fire-d/wiki/Setup#fire-id).  
   However, most likely you want to change some other properties from their default value, for example the damage and the source block. More on this below.
4. Building the `Fire`:  
   It's as simple as calling `build()`.
5. Registering the `Fire`:  
   Once you have built your `Fire` instance, pass it as parameter to `FireManager.registerFire(Fire)`.

For example, here's how Soul Fire is registered using the API:
```java
// Inside Soul Fire'd mod class
public SoulFiredLoader() {
    FireManager.registerFire(
      FireManager.fireBuilder()
        .setModId(MODID)
        .setId(FireManager.SOUL_FIRE_ID)
        .setDamage(2)
        .setSourceBlock(Blocks.SOUL_FIRE)
      .build()
    );
  }
```
It's also possible, and suggested, to save and reuse a single `FireBuilder` instance if you have to register multiple fires. `FireBuilder.reset()` can be used to reset each value to its default, but you can also just change the Fire Id and reuse other values.  
It's important to note that attempting to build a `Fire` before setting both Mod Id and Fire Id will **throw**.  
Trying to register multiple Fires with the same Fire Id won't throw, but only the first `Fire` will be registered and an error will be logged for the other ones.

The damage value can even be negative, in which case it will **heal** instead of **hurting**. More on this below.

## More on registering
TODO

## Overriding enchantments
TODO

## Client sided API
TODO