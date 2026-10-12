# Networking

`Networking` registers play-phase payloads once in common code. The library registers them with the networking API of
each loader. Handlers always run on the main thread (client or server thread).

## Example

A button in a screen asks the server to sort the open container. The server replies with the number of sorted
stacks.

```java
public record SortRequestPayload() implements CustomPacketPayload {
    public static final Type<SortRequestPayload> TYPE = new Type<>(Identifier.fromNamespaceAndPath(MyMod.MOD_ID, "sort_request"));
    public static final StreamCodec<ByteBuf, SortRequestPayload> STREAM_CODEC = StreamCodec.unit(new SortRequestPayload());

    @Override
    public Type<SortRequestPayload> type() {
        return TYPE;
    }
}

public record SortResultPayload(int sortedStacks) implements CustomPacketPayload {
    public static final Type<SortResultPayload> TYPE = new Type<>(Identifier.fromNamespaceAndPath(MyMod.MOD_ID, "sort_result"));
    public static final StreamCodec<ByteBuf, SortResultPayload> STREAM_CODEC =
            ByteBufCodecs.VAR_INT.map(SortResultPayload::new, SortResultPayload::sortedStacks);

    @Override
    public Type<SortResultPayload> type() {
        return TYPE;
    }
}
```

Register them during mod initialization:

```java
public final class MyPayloads {

    public static void init() {
        Networking.registerServerbound(SortRequestPayload.TYPE, SortRequestPayload.STREAM_CODEC, (payload, context) -> {
            ServerPlayer player = context.serverPlayer();
            int sorted = ContainerSorter.sort(player.containerMenu);
            context.reply(new SortResultPayload(sorted));
        });

        // Don't use client classes here directly, delegate to a client-only class
        Networking.registerClientbound(SortResultPayload.TYPE, SortResultPayload.STREAM_CODEC,
                (payload, context) -> MyClientHandlers.showSortResult(payload));
    }
}
```

Send them:

```java
// on the client
Networking.sendToServer(new SortRequestPayload());

// on the server
Networking.sendToPlayer(player, new SortResultPayload(12));
```

## Registering

| Method | Direction |
|---|---|
| `registerClientbound(type, codec, clientHandler)` | server → client |
| `registerServerbound(type, codec, serverHandler)` | client → server |
| `registerBidirectional(type, codec, clientHandler, serverHandler)` | both |

Payloads must be registered during mod initialization. Registering later throws an `IllegalStateException`, and so does
registering the same id twice. `Networking.isRegistered(type)` tells you whether a payload is already registered.

## Sending

| Method | Receivers |
|---|---|
| `sendToServer(payload)` | the server, only call it on the client |
| `sendToPlayer(player, payload)` | one player |
| `sendToAllPlayers(server, payload)` | every player on the server |
| `sendToPlayersInDimension(level, payload)` | every player in one dimension |
| `sendToPlayersNear(level, excluded, x, y, z, radius, payload)` | players within `radius` blocks, `excluded` can be `null` |
| `sendToPlayersTrackingEntity(entity, payload)` | players that can see the entity |
| `sendToPlayersTrackingEntityAndSelf(entity, payload)` | the same, plus the entity itself if it's a player |

## PayloadContext

Each handler receives a `PayloadContext`:

- `player()`: the receiving player on the client, the sending player on the server
- `serverPlayer()`: the sending `ServerPlayer`, throws on the client
- `isClientSide()`: `true` if the payload was received by the client
- `reply(payload)`: sends a payload back to the other side

## Notes

- Client handlers are stored in common code, which also runs on a dedicated server. Keep client-only classes like
  `Minecraft` out of the lambda and call a separate client class instead, as in the example.
- On Forge the library only opens its network channel if at least one payload is registered. A channel would make
  vanilla clients unable to join.
- To sync data that belongs to an entity, [Entity Data](Entity-Data) is usually easier than your own payload.
