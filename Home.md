# Blueprint

Blueprint is a small Java module set for component loading and service access. It is mainly built for Paper and Velocity plugins, but the `blueprint-api` module can be used in any Java project that wants a simple singleton-style service registry through `Services`, such as Discord bots, standalone tools, or shared application modules.

For Minecraft plugins, Blueprint keeps common setup out of your main class and lets the project read like a set of focused services, controllers, listeners, commands, and configs.

- component scanning and constructor injection
- a simple service registry
- config loading through [ConfigLib](https://github.com/Exlll/ConfigLib)
- [ACF](https://github.com/aikar/commands) command manager setup
- helper utilities for text, random values, time, and items
- an optional [PacketEvents](https://github.com/retrooper/packetevents) menu module

## Why Blueprint

Blueprint is mostly about removing glue code. Your application entrypoint should not need to know how every service is created. In Minecraft plugins, that also means the main class should not need to manually wire every listener, command, config, and task.

### Startup And Listeners

Without Blueprint, the main class quickly becomes the place where everything is created and passed around:

```java
public final class ExamplePlugin extends JavaPlugin {

    private SettingsConfig settings;
    private UserService userService;

    @Override
    public void onEnable() {
        this.settings = new SettingsConfig();
        this.userService = new UserService(settings);

        getServer().getPluginManager().registerEvents(new JoinListener(userService, settings), this);
    }
}
```

With Blueprint, the entrypoint only starts the framework and the listener asks for what it needs:

```java
public final class ExamplePlugin extends JavaPlugin implements BlueprintModule {

    @Override
    public void onEnable() {
        Blueprint.register(this);
    }
}
```

```java
@BlueprintComponent
@AllArgsConstructor
public final class JoinListener implements Listener {

    private final UserService userService;
    private final SettingsConfig settings;
}
```

### Commands And Configs

Without Blueprint, commands usually need manual construction and shared objects passed through the main class:

```java
public final class ExamplePlugin extends JavaPlugin {

    private MessagesConfig messages;
    private SettingsConfig settings;

    @Override
    public void onEnable() {
        this.messages = new MessagesConfig();
        this.settings = new SettingsConfig();

        getCommand("admin").setExecutor(new AdminCommand(messages, settings));
    }
}
```
```yaml
name: ExamplePlugin
main: com.example.ExamplePlugin
version: 1.0

commands:
  admin:
    description: Admin command
```

With Blueprint, configs and the command manager are just constructor parameters:

```java
@BlueprintComponent
@CommandAlias("admin")
public final class AdminCommand extends BaseCommand {

    private final MessagesConfig messages;
    private final SettingsConfig settings;

    public AdminCommand(PaperCommandManager commands, MessagesConfig messages, SettingsConfig settings) {
        this.messages = messages;
        this.settings = settings;

        commands.registerCommand(this);
    }

    @Subcommand("reload")
    public void reload(CommandSender sender) {
        messages.reload();
        settings.reload();

        sender.sendMessage(Text.translate(messages.getReloadedPlugin()));
    }
}
```

```java
@Getter
@BlueprintComponent
@Configuration
public final class MessagesConfig extends AbstractConfig {

    public MessagesConfig() {
        super("messages.yml");
    }

    public String reloadedPlugin = "<green>Reloaded.";
}
```

## Basic Flow

For Minecraft plugins, the usual project flow is:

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
6. [[Menu]]

For a Velocity plugin, read:

1. [[Installation]]
2. [[Velocity Setup]]
3. [[Components and Services]]
4. [[Configuration]]
5. [[Commands]]
6. [[Menu]]

Use [[Helpers]] as a reference page. Use [[Project Patterns]] when starting a larger plugin or splitting code into shared modules.

## Modules

| Module | Use it for |
| --- | --- |
| `blueprint-api` | `@BlueprintComponent`, `Services`, component loading for Minecraft and non-Minecraft Java projects |
| `blueprint-helper` | text, small caps, random, time, pair utilities |
| `blueprint-configuration` | `AbstractConfig` and ConfigLib loading |
| `blueprint-paper` | Paper bootstrap, Paper ACF manager, Bukkit listener registration, Bukkit config serializers |
| `blueprint-velocity` | Velocity bootstrap, Velocity ACF manager, Velocity event listener registration |
| `blueprint-menu` | Optional PacketEvents inventory menus |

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
