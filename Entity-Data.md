# Entity Data

`EntityDataRegistry` and `EntityDataType` attach data to entities from common code. The data is saved together with
the entity and can be synced to clients and kept when a player respawns.

Values are **immutable**, like data components: to change data, set a new value. Records work best.

## Example

Players have mana. The HUD shows it, so it is synced to the player itself and kept when the player dies.

```java
public record Mana(int value, int max) {
    public static final Codec<Mana> CODEC = RecordCodecBuilder.create(instance -> instance.group(
            Codec.INT.fieldOf("value").forGetter(Mana::value),
            Codec.INT.fieldOf("max").forGetter(Mana::max)
    ).apply(instance, Mana::new));

    public static final StreamCodec<ByteBuf, Mana> STREAM_CODEC = StreamCodec.composite(
            ByteBufCodecs.VAR_INT, Mana::value,
            ByteBufCodecs.VAR_INT, Mana::max,
            Mana::new);

    public Mana add(int amount) {
        return new Mana(Math.clamp(value + amount, 0, max), max);
    }
}
```

```java
public final class MyEntityData {
    public static final EntityDataRegistry ENTITY_DATA = EntityDataRegistry.create(MyMod.MOD_ID);

    public static final EntityDataType<Mana> MANA = ENTITY_DATA.register("mana",
            EntityDataType.builder(Mana.CODEC, new Mana(0, 100))
                    .sync(Mana.STREAM_CODEC, EntityDataType.SyncTarget.SELF)
                    .copyOnDeath());

    // Loads the class, call it from your mod initialization
    public static void init() {}
}
```

Using it on the server:

```java
Mana mana = MyEntityData.MANA.get(player);          // the default value if nothing was set

MyEntityData.MANA.set(player, mana.add(10));
MyEntityData.MANA.update(player, current -> current.add(10));   // the same in one call

boolean hasMana = MyEntityData.MANA.has(player);
MyEntityData.MANA.remove(player);                    // get() returns the default value again
```

On the client, `MyEntityData.MANA.get(Minecraft.getInstance().player)` returns the synced value, e.g. to draw the HUD.

## Builder options

`EntityDataType.builder(codec, defaultValue)` needs:

- **codec**: saves the value together with the entity
- **defaultValue**: what `get(...)` returns while the entity has no value. It is not saved or synced.

Optional settings:

| Method | Effect |
|---|---|
| `sync(streamCodec)` | syncs the value to all players that can see the entity, and to the entity itself if it's a player |
| `sync(streamCodec, syncTarget)` | syncs to the given `SyncTarget` |
| `copyOnDeath()` | keeps the value when a player dies and respawns |
| `copyOnDeath(condition)` | keeps the value on death only if `condition` is true for the player that died |

### SyncTarget

| Value | Receivers |
|---|---|
| `TRACKING_AND_SELF` (default) | players that can see the entity, plus the entity itself if it's a player |
| `SELF` | only the entity itself, so it is never synced for entities that aren't players. Good for HUD data. |
| `TRACKING` | players that can see the entity, but not the entity itself |

Clients get the current values when they start seeing an entity, and when they log in, respawn or change dimension.
After that, every `set`, `update` and `remove` on the server is sent right away.

### Respawn

- **Death**: only types with `copyOnDeath()` are kept, or with `copyOnDeath(condition)` if the condition is true.
- **Returning from the End**: every value is kept, conditions are not checked.

The condition receives the `ServerPlayer` that died, so it can check game rules, configs or the player itself:

```java
// only with the keepInventory game rule, like the vanilla inventory
EntityDataType.builder(Mana.CODEC, new Mana(0, 100))
        .copyOnDeath(player -> player.level().getGameRules().get(GameRules.KEEP_INVENTORY));

// only if a config option is enabled
EntityDataType.builder(Mana.CODEC, new Mana(0, 100))
        .copyOnDeath(player -> MyConfig.keepManaOnDeath);
```

The condition is checked on every death, so a changed game rule or config applies right away.

## Notes

- Register types during mod initialization, on client **and** server. Synced types must exist on both sides.
- Only call `set`, `update` and `remove` on the server if the value should be synced. Changes on the client stay on
  that client.
- Changing a field of a mutable value without calling `set` is neither synced nor guaranteed to be saved. Keep values
  immutable.
- Every id can only be registered once, a second `register` with the same id throws an `IllegalArgumentException`.
- Fabric and NeoForge use their own data attachments for this, so the data shows up there under the same id (e.g.
  `mymod:mana`). Forge has no data attachments, so the library stores the data itself under
  `resourcelibrary:entity_data` in the entity NBT.
