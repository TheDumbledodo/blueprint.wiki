# Blueprint

Blueprint is a small module set for Paper and Velocity plugins. It keeps common plugin setup in one place:

- component scanning and constructor injection
- a simple service registry
- config loading through ConfigLib
- ACF command manager setup
- helper utilities for text, random values, time, and items
- an optional PacketEvents menu module

The usual project shape is the same one used by `donofa-events` and the minigames plugins:

1. Add the platform module to the plugin.
2. Call `Blueprint.register(...)` in the platform entrypoint.
3. Mark services, commands, listeners, tasks, and configs with `@BlueprintComponent`.
4. Use constructor parameters instead of manual lookups where possible.

## Reading Order

For a Paper plugin, read:

1. [[Installation]]
2. [[Paper Setup]]
3. [[Components and Services]]
4. [[Configuration]]
5. [[Commands]]
6. [[Menu]] if the plugin uses packet menus

For a Velocity plugin, read:

1. [[Installation]]
2. [[Velocity Setup]]
3. [[Components and Services]]
4. [[Configuration]]
5. [[Commands]]

Use [[Helpers]] as a reference page. Use [[Project Patterns]] when starting a larger plugin or splitting code into shared modules.

## Modules

| Module | Use it for |
| --- | --- |
| `blueprint-api` | `@BlueprintComponent`, `Services`, component loading |
| `blueprint-helper` | text, small caps, random, time, pair utilities |
| `blueprint-configuration` | `AbstractConfig` and ConfigLib loading |
| `blueprint-paper` | Paper bootstrap, Paper ACF manager, Bukkit listener registration, Bukkit config serializers |
| `blueprint-velocity` | Velocity bootstrap, Velocity ACF manager, Velocity event listener registration |
| `blueprint-menu` | Optional PacketEvents inventory menus |

`blueprint-menu` is intentionally separate. Paper and Velocity projects only get menus when they add the menu module and call `BlueprintMenu.init(...)`.

## Minimal Paper Plugin

```java
public final class ExamplePlugin extends JavaPlugin implements BlueprintModule {

    @Override
    public void onEnable() {
        Blueprint.register(this);
    }
}
```

## Minimal Velocity Plugin

```java
@Plugin(id = "example", name = "Example", version = "1.0.0")
public final class ExamplePlugin implements BlueprintModule {

    private final ProxyServer server;
    private final Path dataDirectory;
    private final Logger logger;

    @Inject
    public ExamplePlugin(ProxyServer server, @DataDirectory Path dataDirectory, Logger logger) {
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

## What Happens On Register

`Blueprint.register(...)` registers the platform objects first, then loads every `@BlueprintComponent` under the main plugin package.

On Paper it also:

- registers `Plugin`, `BlueprintModule`, and `PaperCommandManager`
- registers Bukkit `Listener` components with the plugin manager
- sets Bukkit serializers for config values such as `Location`, `ItemStack`, `Vector`, `PotionEffect`, and similar Bukkit types

On Velocity it also:

- registers `ProxyServer`, `Logger`, `BlueprintModule`, and `VelocityCommandManager`
- registers components that contain Velocity `@Subscribe` methods with the event manager

See [[Components and Services]] for the injection rules.
