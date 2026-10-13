# Resource Library

Resource Library is a multiloader library for **Fabric**, **NeoForge** and **Forge**. It gives your mod one API in
common code, and the library maps it to each loader.

| Feature | What it does |
|---|---|
| [Registration](Registration) | Register items, blocks and anything else with one call for every loader |
| [Networking](Networking) | Register payloads once, send them from common code |
| [Entity Data](Entity-Data) | Attach data to entities, saved with the entity and optionally synced |
| [Key Mappings](Key-Mappings) | Register client key mappings once, optionally with a press handler |
| [Item Tooltip](Item-Tooltip) | Data component for extra tooltip lines on items |
| [Crafting Remainder](Crafting-Remainder) | Items whose crafting remainder depends on the used stack |
| [Loot Modifiers](Loot-Modifiers) | Add items to loot tables and change dropped stacks |
| [Resource Packs](Resource-Packs) | Ship optional built-in resource packs with your mod |

## Installation

The library is published to `https://maven.morthen.net/releases`. The version is `<minecraft version>-<library version>`,
e.g. `26.3-5.0.0`.

`settings.gradle.kts` (or the `repositories` block of your build):

```kotlin
repositories {
    maven("https://maven.morthen.net/releases")
}
```

`gradle.properties`:

```properties
resourcelibrary=26.3-5.0.0
```

Each subproject depends on its matching artifact:

```kotlin
val resourcelibrary = providers.gradleProperty("resourcelibrary").get()

dependencies {
    // common/build.gradle.kts
    implementation("net.morthen:resourcelibrary-common:$resourcelibrary")
    // fabric/build.gradle.kts
    implementation("net.morthen:resourcelibrary-fabric:$resourcelibrary")
    // neoforge/build.gradle.kts
    implementation("net.morthen:resourcelibrary-neoforge:$resourcelibrary")
    // forge/build.gradle.kts
    implementation("net.morthen:resourcelibrary-forge:$resourcelibrary")
}
```

Then declare the dependency in your mod metadata. The mod id is `resourcelibrary`:

```json
// fabric.mod.json
"depends": {
    "resourcelibrary": "*"
}
```

```toml
# neoforge.mods.toml / mods.toml
[[dependencies.${mod_id}]]
    modId = "resourcelibrary"
    type = "required"
    versionRange = "[5.0.0,)"
    ordering = "AFTER"
    side = "BOTH"
```

## When to call the API

Most features have to be set up during **mod initialization**: in the mod constructor on NeoForge and Forge, and in
`onInitialize()` on Fabric. The usual multiloader pattern is one `commonInit()` method in common code that every
loader calls:

```java
public class MyMod {
    public static final String MOD_ID = "mymod";

    public static void commonInit() {
        MyItems.init();
        MyPayloads.init();
        MyEntityData.init();
    }
}
```

Each page says what has to happen during initialization and what fails if you are too late.
