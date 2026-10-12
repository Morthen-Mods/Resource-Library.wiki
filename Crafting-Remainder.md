# Crafting Remainder

`CraftingRemainderItem` is an item whose crafting remainder depends on the stack that was used. A typical use is a tool
that loses durability with every craft and breaks at the end.

Vanilla only supports a fixed remainder (`Item.Properties#craftRemainder`, e.g. the empty bucket of a milk bucket),
and each loader has its own hook for dynamic remainders. `CraftingRemainderItem` forwards all of them to one method.

## Example

A hammer that is used in recipes and takes 1 damage per craft:

```java
public class HammerItem extends CraftingRemainderItem {

    public HammerItem(Properties properties) {
        super(properties);
    }

    @Override
    public @Nullable ItemStackTemplate getRemainingItem(ItemStack stack) {
        if (stack.getDamageValue() + 1 >= stack.getMaxDamage()) {
            return null;    // the hammer breaks, nothing is left in the grid
        }

        ItemStack damaged = stack.copy();
        damaged.setDamageValue(stack.getDamageValue() + 1);
        return ItemStackTemplate.fromNonEmptyStack(damaged);
    }
}
```

```java
public static final RegistryObject<Item, HammerItem> HAMMER = ITEMS.register("hammer",
        key -> new HammerItem(new Item.Properties().setId(key).durability(64)));
```

Any shapeless or shaped recipe that uses `mymod:hammer` now returns a damaged hammer.

## Notes

- `stack` is the stack that was used in the recipe. Don't modify it, copy it as in the example.
- Return `null` for no remainder, or `getCraftingRemainder()` for the fixed remainder from
  `Item.Properties#craftRemainder`.
- If your item needs a different base class (e.g. `BlockItem`), you can't extend `CraftingRemainderItem`. Copy its
  two `getCraftingRemainder(...)` bridge methods into your class instead, they are the loader hooks.
