# Project Patterns

This page shows the patterns used by the example projects.

## Blueprint Vs Manual Wiring

Blueprint is mostly about removing glue code. The plugin entrypoint should not need to know how every listener, command, config, and service is created.

### Example 1: Startup And Listeners

Without Blueprint, the main class quickly becomes the place where everything is created and passed around:

```java
public final class ExamplePlugin extends JavaPlugin {

    private SettingsConfig settings;
    private UserService userService;

    @Override
    public void onEnable() {
        this.settings = new SettingsConfig();
        this.userService = new UserService(settings);

        getServer().getPluginManager().registerEvents(
                new JoinListener(userService, settings),
                this
        );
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

### Example 2: Commands And Configs

Without Blueprint, commands usually need manual construction and shared objects passed through the main class:

```java
public final class ExamplePlugin extends JavaPlugin {

    private MessagesConfig messages;
    private SettingsConfig settings;

    @Override
    public void onEnable() {
        this.messages = new MessagesConfig();
        this.settings = new SettingsConfig();

        PaperCommandManager commandManager = new PaperCommandManager(this);
        commandManager.registerCommand(new AdminCommand(messages, settings));
    }
}
```

With Blueprint, configs and the command manager are just constructor parameters:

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

```java
@BlueprintComponent
@CommandAlias("admin")
public final class AdminCommand extends BaseCommand {

    private final MessagesConfig messages;
    private final SettingsConfig settings;

    public AdminCommand(PaperCommandManager commands,
                        MessagesConfig messages,
                        SettingsConfig settings) {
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

## Keep Bootstrap Thin

The main class should only register Blueprint and start or stop external systems.

```java
public final class ExamplePlugin extends JavaPlugin implements BlueprintModule {

    @Override
    public void onEnable() {
        Blueprint.register(this);

        Services.loadIfPresent(RedisPacketService.class).connect();
    }

    @Override
    public void onDisable() {
        Services.loadIfPresent(RedisPacketService.class).close();
    }
}
```

The services, commands, listeners, and tasks stay in components.

## Let Constructors Wire The Project

Prefer this:

```java
@BlueprintComponent
@AllArgsConstructor
public final class QueueController {

    private final MinigameQueueService queueService;
    private final SettingsConfig settings;
}
```

over looking up everything manually inside each method.

## Start Tasks In Their Constructor

For task components, inject what the task needs and schedule it once.

```java
@BlueprintComponent
public final class CooldownTask extends BukkitRunnable {

    public CooldownTask(Plugin plugin, SettingsConfig settings) {
        runTaskTimerAsynchronously(plugin, 0L, settings.getCallSeconds() * 20L);
    }

    @Override
    public void run() {
        // task work
    }
}
```

## Register APIs After Blueprint

If your plugin exposes its own API, back the API implementation with `Services.loadIfPresent(...)`.

```java
Blueprint.register(this);

ExampleAPI.instance(new ExampleAPIProvider() {

    @Override
    public QueueService getQueueService() {
        return Services.loadIfPresent(QueueService.class);
    }
});
```
