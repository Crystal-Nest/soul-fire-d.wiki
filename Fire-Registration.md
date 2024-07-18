## Registering

To make the API aware of your custom fire you need to register it.  
Registration must be done in your mod loader class to work properly.

Let's break down in small steps how registering is done:
1. Creating a `Fire`:  
  A `Fire` instance is nothing more than a representation of your fire within the API.  
  You need to register one to make the API aware of your fire and handle its behaviors.

2. Getting a `Fire.Builder`:  
  To create a `Fire` instance you need a `Fire.Builder`.  
  To get one simply call `FireManager#fireBuilder()` and pass your [Fire Type](https://github.com/Crystal-Nest/soul-fire-d/wiki/Fire#fire-type).

3. Tweaking the `Fire`:  
  The `Fire` about to be built will be constructed using the Fire Type provided to the `Fire.Builder` during initialization or reset.  
  However you may want to change some other properties from their default value, for example the damage. More on this below.

4. Building the `Fire`:  
  It's as simple as calling `Fire.Builder#build()`.

5. Registering the `Fire`:  
  Once you have built your `Fire` instance, pass it as parameter to `FireManager#registerFire(Fire)`.

Here is a simple example of registering two different `Fire`s:
```java
public final class CommonModLoader {
  /**
   * Initialize common operations across loaders.
   */
  public static void init() {
    Fire.Builder fireBuilder = FireManager.fireBuilder(new ResourceLocation(Constants.MOD_ID, "custom_fire"));
    FireManager.registerFire(fireBuilder.setLight(12).setDamage(3).build());
    fireBuilder.reset("healing_fire");
    FireManager.registerFire(fireBuilder.setDamage(-2).setInvertHealAndHarm(true).build());
  }
}
```

It's also possible, and suggested, to save and reuse a single `FireBuilder` instance if you have to register multiple fires. `FireBuilder#reset()` can be used to reset each value to its default. If you use the `FireBuilder#reset(String)` overload, like in the example, the Mod Id will not be reset.  
Trying to register multiple Fires with the same Fire Id won't throw, but only the first `Fire` will be registered and an error will be logged for the other ones.

## Fire Builder

WIP

### Before 1.21

WIP

### Before 1.19.4

WIP

## Tweaking enchantments

### Since 1.21

Since Minecraft 1.21, enchantments are now exclusively data driven.  
For this reason, all classes related to building and registering Fire enchantments via code have been removed, and it's now needed to create the enchantments via JSON files.  
Of course, Soul Fire'd provides an enchantment effect for this.  
Read more about custom Fire data driven enchantments in the [dedicated wiki section](https://github.com/Crystal-Nest/soul-fire-d/wiki/Server-resources#enchantments).

### Before 1.21

Each registered `Fire` comes by default with its own Fire Aspect and Flame enchantments, each with its own configuration.  
To remove an enchantment altogether, just call its remove method when building your `Fire`.  
To instead tweak the configuration of an enchantment you need to call its set config method when building your `Fire` and using the provided `FireEnchantmentBuilder` instance to change what you'd like to change.  
For example, suppose you have a couple of configuration options to set whether the enchantments are treasure:
```java
// When building and registering a Fire.
.setFireAspectConfig(builder -> builder.setEnabled(ModConfig::getCustomFireAspectIsTreasure))
.setFlameConfig(builder -> builder.setEnabled(ModConfig::getCustomFlameIsTreasure))
```
This way whether the enchantments are considered treasure, the same way as Mending, depends on the value read from the mod configuration.  
Another example may be calling `FireEnchantmentBuilder#setRarity(Rarity)` to change the rarity of the enchantment.

Each `FireEnchantmentBuilder` method has an overload that, instead of taking directly the value, it takes a `Supplier` of that value, to allow a dynamic configuration for enchantments.  
The only exceptions to this are `FireEnchantmentBuilder#setEnabled(Supplier<Boolean>)`, `FireEnchantmentBuilder#setCompatibility(Function<Enchantment, Boolean>)` and `FireEnchantmentBuilder#setRarity(Rarity)` that only have the mentioned signatures.

It's also possible to tweak the applied fire duration by setting the duration property when building the enchantment.  
Like most other properties, it can either take a supplier (actually a `TriFunction` giving access to the attacker, target, and default duration) or a raw value. It defaults to Vanilla Fire Aspect and Flame durations.  
If you need the enchantment level when calculating the duration for a Fire Aspect, you can just divide by 4 the default duration.

## Registering another mod's fire

Once registering is done, everything is set for the Fire to work properly.  
This means you can also register another mod's fire and it will work as well!  
However, make sure all the [Client](https://github.com/Crystal-Nest/soul-fire-d/wiki/Client-resources) and [Server](https://github.com/Crystal-Nest/soul-fire-d/wiki/Server-resources) resources are there, possibly adding the missing ones.

If your mod's aim is **only** to register other mods `Fire`s, you might consider using [Data Driven Fires](https://github.com/Crystal-Nest/soul-fire-d/wiki/Data-Driven-Fires).
