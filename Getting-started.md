## Add as a dependency

Since Soul Fire'd is built on a MultiLoader environment, you can depend on it regardless of whether you use a MultiLoader environment too or not.  

###### Note: if you're not using a MultiLoader environment, the root `build.gradle` and the loader-specific `build.gradle` are the same, and you don't need Soul Fire'd common module.

### Crystal Nest Maven repository

In your root `build.gradle` add the following repository:
```groovy
repositories {
  maven {
    name = "Crystal Nest"
    url = "https://maven.crystalnest.it"
  }
}
```

### Specify Soul Fire'd version

In your `gradle.properties` add this line:
```groovy
soul_fire_d_version = 4.0.0
```
Make sure to point to the latest version.

### Import Soul Fire'd common module

In your common `build.gradle` add the following dependency:
```groovy
dependencies {
  implementation "it.crystalnest:soul-fire-d-common:${minecraft_version}-${soul_fire_d_version}"
}
```

### Import Soul Fire'd loader-specific modules

<details> 
  <summary>Fabric</summary>

  In your fabric `build.gradle` add the following dependency:
  ```groovy
  dependencies {
    modImplementation "it.crystalnest:soul-fire-d-fabric:${minecraft_version}-${soul_fire_d_version}"
  }
  ```
</details>

<details> 
  <summary>NeoForge</summary>

  In your neoforge `build.gradle` add the following dependency:
  ```groovy
  dependencies {
    implementation "it.crystalnest:soul-fire-d-neoforge:${minecraft_version}-${soul_fire_d_version}"
  }
  ```

  ###### The NeoForge module is available since version 1.20.2.
</details>

<details> 
  <summary>Forge</summary>

  In your forge `build.gradle` add the following dependency:
  ```groovy
  dependencies {
    implementation fg.deobf("it.crystalnest:soul-fire-d-forge:${minecraft_version}-${soul_fire_d_version}")
  }
  ```

  ###### The Forge module is unavailable since version 1.21.
</details>

### Declare Soul Fire'd dependency

Depending on the mod loader, you need to declare Soul Fire'd dependency in different ways.

<details> 
  <summary>Fabric</summary>

  In your `fabric.mods.json` add the following dependency:
  ```json
  "depends": {
    "soul_fire_d": "^${soul_fire_d_version}"
  }
  ```
</details>

<details> 
  <summary>NeoForge</summary>

  In your `mods.toml` (`neoforge.mods.toml` since 1.20.5) add the following dependency:
  ```toml
  [[dependencies.${mod_id}]]
    modId = "soul_fire_d"
    type = "required"
    versionRange = "[${soul_fire_d_version},)"
    ordering = "NONE"
    side = "BOTH"
  ```
</details>

<details> 
  <summary>Forge</summary>

  In your `mods.toml` add the following dependency:
  ```toml
  [[dependencies.${mod_id}]]
    modId = "soul_fire_d"
    mandatory = true
    versionRange = "[${soul_fire_d_version},)"
    ordering = "NONE"
    side = "BOTH"
  ```
</details>