## Registering
To make the API aware of your custom fire you need to register it.  
It's **very important** to register your fire inside your mod constructor.  
Let's break down in small steps how registering is done:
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

## Building a Fire
Here's a description of each `FireBuilder` method, one by one with detailed explanation:
- `setModId(String)`  
  Sets the Mod Id, required.
- `setId(String)`  
  Sets the Fire Id, required.
- `setDamage(float)`  
  Sets the damage, defaults to `1.0F`.  
  The damage can be either positive or negative. If negative the Fire will harm while if positive the Fire will heal.  
  What just said can change when applied to undead mobs such as zombies and skeleton as explained below.
- `setInvertHealAndHarm(boolean)`  
  Sets the flag for inverting heal and harm for undeads, defaults to `false`.  
  Determines whether to invert heal and harm for undeads.  
  For example, if when set to `false` it harms mobs all the same, when set to `true` it will harm normal mobs and heal undeads like zombies and skeletons. Vice versa if when `false` it heals, when set to `true` it will heal normal mobs but harm undeads.
- `setInFire(String)`  
  Sets the `DamageSource` for when an entity is in or on a block providing fire, defaults to `DamageSource.IN_FIRE`.  
  The only reason to change this from default is if you want a custom death message for your Fire, as the only parameter is the message id.
- `setInFire()`  
  Same as above, except the message id is generated from the Fire Id as `"in_" + id + "_fire"`.  
  An `IllegalStateException` will be thrown if called before setting the Fire Id.
- `setOnFire(String)`  
  Sets the `DamageSource` for when an entity is burning, defaults to `DamageSource.ON_FIRE`.  
  The only reason to change this from default is if you want a custom death message for your Fire, as the only parameter is the message id.
- `setOnFire()`  
  Same as above, except the message id is generated from the Fire Id as `"on_" + id + "_fire"`.  
  An `IllegalStateException` will be thrown if called before setting the Fire Id.
- `setHurtSound(SoundEvent)`  
  Sets the hurt sound to play when a player is taking damage from the Fire, defaults to the hurt sound of normal fire.
- `setSourceBlock(BlockState)`  
  Sets the `BlockState` associated with the Fire, required.  
  The `BlockState` is currently used only in Forge when the `RenderBlockScreenEffectEvent` is dispatched.  
  Prefer the below method to this one.
- `setSourceBlock(Block)`  
  Sets the `BlockState` to the default BlockState of the given `Block`, required.
  Same as above, but preferred.
- `setFireAspect(Enchantment)`  
  Sets the Fire Aspect Enchantment for the Fire, defaults to a new `FireTypedAspectEnchantment`.  
  The Enchantment **must** implement the `FireTyped` interface otherwise it will not be set.  
  More on this below.
- `setFlame(Enchantment)`  
  Sets the Flame Enchantment for the Fire, defaults to a new `FireTypedAspectEnchantment`.  
  The Enchantment **must** implement the `FireTyped` interface otherwise it will not be set.  
  More on this below.
- `reset()`  
  Resets all values cached in the `FireBuilder` to their default or to `null`.  
- `build()`  
  Returns a new `Fire` instance.  
  If either Fire Id or Mod Id are not valid the method will throw an `IllegalStateException`.

## Registering another mod's fire
Once registering is done, everything is set for the Fire to work properly.  
This means you can also register another mod's fire and it will work!  
However you need to make sure the [Setup](https://github.com/Nyphet/soul-fire-d/wiki/Setup) is thoroughly followed, eventually adding the missing translations for enchantments or a texture pack to setup the fire sprites correctly.

## Overriding enchantments
For each registered Fire a pair of enchantments needs to be created for consistency.  
Fire Aspect and Flame will be created by default both with the following characteristics: very rare, not only treasure, tradeable, discoverable and not a curse.  
If you wish to change these characteristics you can use `setFireAspect(Enchantment)` and `setFlame(Enchantment)` passing respectively a new `FireTypedAspectEnchantment` and a new `FireTypedArrowEnchantment` with the flags tweaked.  
If you want more fine grained control over your enchantments you can extend both classes previously mentioned and override the behaviors you wish to change.  

## Client sided API
For Server side compatibility there's a part of the API that's only for the Client side. As such it must **never** be used Server side and if you really need to use it you need to check your current environment to avoid crashes.  
For example a strategy could be to isolate your Client sided code in a package and use a static class of that package as an intermediary.  
This way you can safely check your environment and then, only if Client side, call your static methods.  
The Client sided API contains just the part responsible for handling the Fire sprites.  
`FireClientManager` contains a copy of the list of registered `Fire`s, with the difference being that all Fires in here are `FireClient`s and just have references to the Mod Id, Fire Id and the sprites.  
It is possible to get any Fire sprite using the apposite methods in `FireClientManager`.