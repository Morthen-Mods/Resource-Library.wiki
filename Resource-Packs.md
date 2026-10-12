# Resource Packs

`ResourcePackRegistry` ships optional resource packs inside your mod jar. They show up in the resource pack screen as
built-in packs, and players can turn them on and off like any other pack.

## Example

A mod with a dark variant of its GUI textures.

Put the pack into `src/main/resources/resourcepacks/<pack name>/`, the same way a pack lies in the `resourcepacks`
folder:

```
src/main/resources/
└── resourcepacks/
    └── mymod_dark_ui/
        ├── pack.mcmeta
        └── assets/
            └── mymod/
                └── textures/gui/container.png
```

Register it during mod initialization:

```java
ResourcePackRegistry packs = ResourcePackRegistry.getInstance(MyMod.MOD_ID);
packs.register("mymod_dark_ui", "Dark UI");
```

The first argument is the folder name under `resourcepacks/`, the second is the name shown in the pack screen.

## Notes

- Packs are disabled by default, players turn them on in the resource pack screen.
- Resource packs are client-only. Registering on a dedicated server has no effect, so you can call it from common code.
- `getInstance(modId)` returns a new registry for your mod every time. The mod id has to be the id of the mod that
  contains the pack, because the pack is loaded from that mod's jar.
- `register(Identifier, displayName)` is also available if the pack lies in the jar of another namespace.
- Registering the same pack twice logs an error and keeps the first registration.
