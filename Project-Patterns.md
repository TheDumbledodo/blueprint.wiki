# Project Patterns

This page shows the patterns used by the example projects.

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
