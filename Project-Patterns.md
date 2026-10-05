# Project Patterns

## Keep The Main Class Small

It should only start Blueprint and external connections:

```java
@Override
public void onEnable() {
    Blueprint.register(this);
    Services.loadIfPresent(RedisService.class).connect();
}

@Override
public void onDisable() {
    Services.loadIfPresent(RedisService.class).close();
}
```

## Ask For Things In The Constructor

```java
@BlueprintComponent
@AllArgsConstructor
public final class QueueController {

    private final QueueService queueService;
    private final SettingsConfig settings;
}
```

Don't look services up inside every method.

## Start Tasks In Their Constructor

```java
@BlueprintComponent
public final class CooldownTask extends BukkitRunnable {

    public CooldownTask(Plugin plugin, SettingsConfig settings) {
        runTaskTimerAsynchronously(plugin, 0L, settings.getSeconds() * 20L);
    }

    @Override
    public void run() {
        // ...
    }
}
```

## Expose An API

```java
Blueprint.register(this);

ExampleAPI.instance(new ExampleAPIProvider() {

    @Override
    public QueueService getQueueService() {
        return Services.loadIfPresent(QueueService.class);
    }
});
```
