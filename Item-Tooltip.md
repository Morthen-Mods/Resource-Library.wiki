# Item Tooltip

`LibDataComponents.TOOLTIP` is a data component with extra tooltip lines for items. It is the mod counterpart to
vanilla's `minecraft:lore`, which is left to datapacks and players.

## Example

```java
public static final RegistryObject<Item, Item> RUBY = ITEMS.register("ruby", key -> new Item(new Item.Properties()
        .setId(key)
        .component(LibDataComponents.TOOLTIP, ItemTooltip.of(
                Component.translatable("tooltip.mymod.ruby"),
                Component.translatable("tooltip.mymod.ruby.rare").withStyle(ChatFormatting.LIGHT_PURPLE)))));
```

```json
{
  "tooltip.mymod.ruby": "A shiny red gem",
  "tooltip.mymod.ruby.rare": "Rare"
}
```

The first line is gray, the second keeps its own color.

## Behavior

- The lines are shown directly after the lore, on every loader.
- Lines without their own color are shown in gray (`ItemTooltip.DEFAULT_STYLE`). Lines with a color keep it.
- Like every component it can be hidden through `minecraft:tooltip_display`.
- It is saved and synced like vanilla components, so it also works with commands and datapacks:

```
/give @s minecraft:stick[resourcelibrary:tooltip=["A plain stick", {text: "Magic!", color: "gold"}]]
```

## Changing the tooltip of a stack

`ItemTooltip` is immutable. Create a new one and set it:

```java
ItemTooltip tooltip = stack.getOrDefault(LibDataComponents.TOOLTIP, ItemTooltip.EMPTY);
stack.set(LibDataComponents.TOOLTIP, tooltip.withLineAdded(Component.literal("Used by " + player.getName().getString())));
```

## Notes

- An `ItemTooltip` has at most `ItemTooltip.MAX_LINES` (256) lines, more throw an `IllegalArgumentException`.
- `lines()` returns the lines as they were passed in, without the default gray style.
- The component type is created eagerly, so you can use it in `Item.Properties` on every loader.
