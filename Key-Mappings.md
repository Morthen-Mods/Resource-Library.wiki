# Key Mappings

`KeyMappingRegistry` registers key mappings from common code. The library registers them with Fabric, NeoForge or
Forge, together with their category.

Key mappings only exist on the **client**. Only use the registry in client code, never in a class that is loaded on a
dedicated server.

## Example

```java
public final class MyKeyMappings {
    public static final KeyMappingRegistry KEY_MAPPINGS = KeyMappingRegistry.create(MyMod.MOD_ID);

    // only checked where it is needed, e.g. with ZOOM.isDown() in a mixin
    public static final KeyMapping ZOOM = KEY_MAPPINGS.register("zoom", InputConstants.KEY_Y);

    // runs on the client thread for every press
    public static final KeyMapping OPEN_BACKPACK = KEY_MAPPINGS.register("open_backpack", InputConstants.KEY_B,
            () -> Networking.sendToServer(new OpenBackpackPayload()));

    // Loads the class, call it from your client initialization
    public static void init() {}
}
```

Call `MyKeyMappings.init()` from your client initialization: the client initializer on Fabric, and the mod constructor
on NeoForge and Forge, only on the client:

```java
// NeoForge
public MyMod(IEventBus eventBus, Dist dist) {
    if (dist.isClient()) MyKeyMappings.init();
}
```

The lang file needs the names of the key mappings and of the category:

```json
{
  "key.mymod.zoom": "Zoom",
  "key.mymod.open_backpack": "Open Backpack",
  "key.category.mymod.controls": "My Mod"
}
```

## Registering

| Method | Effect |
|---|---|
| `register(id, defaultKey)` | keyboard key mapping named `key.<modid>.<id>` |
| `register(id, defaultKey, onPress)` | the same, `onPress` runs for every press |
| `register(keyMapping)` | a key mapping you created yourself |
| `register(keyMapping, onPress)` | the same, `onPress` runs for every press |

`defaultKey` is a key code from `InputConstants`, e.g. `InputConstants.KEY_B`. For anything else, e.g. a
`ToggleKeyMapping`, a mouse button or another name, create the key mapping yourself and put it into the category of
the registry with `getCategory()`:

```java
public static final KeyMapping ATTACK = KEY_MAPPINGS.register(new KeyMapping("key.mymod.attack",
        InputConstants.Type.MOUSE, InputConstants.MOUSE_BUTTON_MIDDLE, KEY_MAPPINGS.getCategory()));
```

## Press handler

`onPress` runs on the client thread at the end of the client tick, once for every press since the last tick. Vanilla
only counts presses while no screen is open, so the handler does not run while typing in a screen.

The handler consumes the presses, so `consumeClick()` of that key mapping always returns `false` elsewhere. `isDown()`
still works.

## Categories

All key mappings of a registry share one category. `KeyMappingRegistry.create(modId)` uses `<modid>:controls`, which is
translated through `key.category.<modid>.controls`. Use `create(modId, category)` for another name, e.g.
`create(MOD_ID, "main")` for `key.category.<modid>.main`. Registries with the same category share it.

## Notes

- Register key mappings during client initialization. Registering later throws an `IllegalStateException`.
- Every name can only be registered once, a second `register` with the same name throws an `IllegalArgumentException`.
