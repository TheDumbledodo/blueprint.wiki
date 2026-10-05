# Velocity Setup

## Main Class

```java
@Plugin(id = "myproxy", name = "MyProxy", version = "1.0.0")
public final class MyProxyPlugin implements BlueprintModule {

    private final ProxyServer server;
    private final Path dataDirectory;
    private final Logger logger;

    @Inject
    public MyProxyPlugin(ProxyServer server, @DataDirectory Path dataDirectory, Logger logger) {
        this.server = server;
        this.dataDirectory = dataDirectory;
        this.logger = logger;
    }

    @Subscribe
    public void onProxyInitialization(ProxyInitializeEvent event) {
        Blueprint.register(this, server, dataDirectory, logger);
    }
}
```

Extra objects can go after the logger: `Blueprint.register(this, server, dataDirectory, logger, apiClient)`.

## Ready To Inject

Your plugin class, `BlueprintModule`, `ProxyServer`, `Logger`, `VelocityCommandManager` and `BlueprintConfiguration`.

## Events

Components with a `@Subscribe` method are registered with the event manager:

```java
@BlueprintComponent
@RequiredArgsConstructor
public final class PlayerListener {

    private final PlayerService playerService;

    @Subscribe
    public void onPostLogin(PostLoginEvent event) {
        playerService.load(event.getPlayer().getUniqueId());
    }
}
```

## Commands

Components that extend `BaseCommand` are registered for you. See [[Commands]].

## Menus

Packet menus work here too. Call `BlueprintPacketMenu.init(PacketEvents.getAPI())` before `Blueprint.register(...)`. See [[Menu]].
