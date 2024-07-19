## Data Driven Enchantments

**_Data driven enchantments are available since Minecraft 1.21 only._**

### Definition

How to define data driven enchantments is out of scope for this wiki, but you can follow these guides:

* [Enchantment definition](https://minecraft.wiki/w/Enchantment_definition)
* [Adding custom enchantments](https://minecraft.wiki/w/Tutorials/Adding_custom_enchantments)

Here you can find examples for a custom Fire Aspect and a custom Flame, specifically the ones provided by this mod.  
You can safely copy-paste them, just make sure to change the `"fire_type"` property to match your Fire Id.

<details>
  <summary>Fire Aspect</summary>

```json
{
  "anvil_cost": 4,
  "description": {
    "translate": "enchantment.minecraft.soul_fire_aspect"
  },
  "effects": {
    "minecraft:post_attack": [
      {
        "affected": "victim",
        "effect": {
          "type": "soul_fire_d:ignite",
          "duration": {
            "type": "minecraft:linear",
            "base": 4.0,
            "per_level_above_first": 4.0
          },
          "fire_type": "soul"
        },
        "enchanted": "attacker",
        "requirements": {
          "condition": "minecraft:damage_source_properties",
          "predicate": {
            "is_direct": true
          }
        }
      }
    ]
  },
  "max_cost": {
    "base": 60,
    "per_level_above_first": 20
  },
  "max_level": 2,
  "min_cost": {
    "base": 10,
    "per_level_above_first": 20
  },
  "primary_items": "#minecraft:enchantable/sword",
  "slots": [
    "mainhand"
  ],
  "exclusive_set": "#soul_fire_d:exclusive_set/fire_aspect",
  "supported_items": "#minecraft:enchantable/fire_aspect",
  "weight": 2
}
```
</details>

<details>
  <summary>Flame</summary>

```json
{
  "anvil_cost": 4,
  "description": {
    "translate": "enchantment.minecraft.soul_flame"
  },
  "effects": {
    "minecraft:projectile_spawned": [
      {
        "effect": {
          "type": "soul_fire_d:ignite",
          "duration": 100.0,
          "fire_type": "soul"
        }
      }
    ]
  },
  "max_cost": {
    "base": 50,
    "per_level_above_first": 0
  },
  "max_level": 1,
  "min_cost": {
    "base": 20,
    "per_level_above_first": 0
  },
  "slots": [
    "mainhand"
  ],
  "exclusive_set": "#soul_fire_d:exclusive_set/flame",
  "supported_items": "#minecraft:enchantable/bow",
  "weight": 2
}
```
</details>

### Ignite effect

WIP

### Exclusive sets

WIP

## Fire Components data

WIP