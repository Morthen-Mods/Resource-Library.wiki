# Registration

`RegistryProvider` registers objects of one registry for one mod, on every loader. It works with every registry,
vanilla or modded: items, blocks, block entities, menus, data components, creative tabs, …

## Example

```java
public final class MyItems {
    public static final RegistryProvider<Item> ITEMS = RegistryProvider.create(MyMod.MOD_ID, Registries.ITEM);
    public static final RegistryProvider<Block> BLOCKS = RegistryProvider.create(MyMod.MOD_ID, Registries.BLOCK);

    public static final RegistryObject<Block, Block> RUBY_BLOCK = BLOCKS.register("ruby_block",
            key -> new Block(BlockBehaviour.Properties.of().setId(key).strength(5.0f)));

    public static final RegistryObject<Item, Item> RUBY = ITEMS.register("ruby",
            key -> new Item(new Item.Properties().setId(key)));

    public static final RegistryObject<Item, BlockItem> RUBY_BLOCK_ITEM = ITEMS.register("ruby_block",
            key -> new BlockItem(RUBY_BLOCK.get(), new Item.Properties().setId(key)));

    // Loads the class, call it from your mod initialization
    public static void init() {}
}
```

The factory receives the `ResourceKey` the object is registered under. Since 1.21.2 items and blocks need it in their
properties (`setId(key)`). If you don't need the key, use the `Supplier` overload:

```java
ITEMS.register("ruby", () -> new Item(new Item.Properties()));
```

## Using a `RegistryObject`

```java
Item ruby = MyItems.RUBY.get();                       // the registered object
Holder<Item> holder = MyItems.RUBY.getHolder();       // its registry holder
Identifier id = MyItems.RUBY.getId();                 // mymod:ruby
ResourceKey<Item> key = MyItems.RUBY.getResourceKey();
boolean registered = MyItems.RUBY.isBound();
```

`getId()` and `getResourceKey()` work right away. `get()` and `getHolder()` only work once the object is in the
registry, otherwise they throw an `IllegalStateException`:

| Loader | Object is registered |
|---|---|
| Fabric | immediately in `register(...)` |
| NeoForge, Forge | during the registry event, after all mod constructors ran |

So never call `get()` on Forge or NeoForge while the mod constructors are still running. Inside the factory of
another object, like `RUBY_BLOCK.get()` above, it's fine, because factories run during the registry event.

## Notes

- Create providers and register objects during mod initialization, before the registries are frozen.
- `RegistryProvider.create(modId, Registries.ITEM)` takes a registry key, so the registry doesn't have to exist yet.
  `RegistryProvider.create(modId, BuiltInRegistries.ITEM)` takes the registry itself.
- `getEntries()` returns an unmodifiable view of everything that was registered through the provider, e.g. to put all
  items into a creative tab.
- On NeoForge the mod id must belong to a loaded mod, because the provider registers on that mod's event bus.
