# Loot Modifiers

Two APIs change loot without replacing the loot table JSON, so they work together with datapacks and other mods:

- `LootTableModifier` adds new items to existing loot tables.
- `LootDropModifier` changes the stacks that a loot table dropped.

## LootTableModifier

### Example

Rubies in dungeon and mineshaft chests, and sometimes from diamond ore:

```java
public final class MyLoot {

    public static void init() {
        LootTableModifier.register(modifier -> {
            // 1 to 3 rubies with a chance of 25 %
            modifier.addItem(MyItems.RUBY, 1, 3, () -> 0.25f,
                    List.of(BuiltInLootTables.SIMPLE_DUNGEON, BuiltInLootTables.ABANDONED_MINESHAFT));

            // exactly 1 ruby with a chance of 5 %
            modifier.addItem(MyItems.RUBY, 1, () -> 0.05f,
                    List.of(Blocks.DIAMOND_ORE.getLootTable().get()));
        });
    }
}
```

Call `MyLoot.init()` during mod initialization.

### addItem

```java
addItem(item, amount, chance, lootTables)
addItem(item, minAmount, maxAmount, chance, lootTables)
```

- **item**: an `ItemLike` (item or block), or a `Supplier` of one such as a `RegistryObject`. A supplier is only
  resolved when the loot table is loaded, so the item doesn't have to be registered yet.
- **amount / minAmount, maxAmount**: how many items drop
- **chance**: a `Supplier<Float>` from `0` to `1`. It is read when the loot tables are loaded, so it can come from a
  config.
- **lootTables**: every loot table that gets the item

Each call adds its own loot pool with one roll, so it never removes or replaces vanilla loot.

### Timing

Since 26.3 loot tables load in parallel, so modifiers must be registered before the first loot table is loaded.
Registering later throws an `IllegalStateException`.

- `LootTableModifier.register(callback)` runs your callback at the right time on every loader. This is the
  recommended way.
- You can also call `LootTableModifier.getInstance().addItem(...)` directly from your mod initialization.

## LootDropModifier

### Example

Gold ore drops raw gold with a custom name:

```java
LootDropModifier.getInstance().modifyItemDrop(Blocks.GOLD_ORE.getLootTable().get(), stack -> {
    if (stack.is(Items.RAW_GOLD)) {
        stack.set(DataComponents.CUSTOM_NAME, Component.literal("Shiny Raw Gold"));
    }
});
```

The modifier is called once for every stack that the loot table drops, including stacks added by a
`LootTableModifier`. It changes the stack in place, so check which item you got, as in the example.

Register drop modifiers during mod initialization.
