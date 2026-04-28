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
public final class QueueController {

    private final MinigameQueueService queueService;
    private final SettingsConfig settings;

    public QueueController(MinigameQueueService queueService, SettingsConfig settings) {
        this.queueService = queueService;
        this.settings = settings;
    }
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

This keeps the public API stable while the internal components remain lazily created.

## Shared Modules

Shared modules should usually depend on small Blueprint modules only:

```kotlin
dependencies {
    compileOnly(libs.blueprint.api)
    compileOnly(libs.blueprint.configuration)
    compileOnly(libs.blueprint.helper)
}
```

Platform modules should depend on the platform bootstrap:

```kotlin
dependencies {
    implementation(libs.blueprint.paper)
}
```

or:

```kotlin
dependencies {
    implementation(libs.blueprint.velocity)
}
```

## Package Layout

Keep shared and platform code under the same base package when you want Blueprint to scan it automatically.

Good:

```text
dev.example.project.PluginMain
dev.example.project.service.UserService
dev.example.project.command.UserCommand
dev.example.project.common.RedisPacketService
```

Not scanned from `dev.example.project.PluginMain`:

```text
dev.example.common.RedisPacketService
```

If a class lives outside the scanned package, load it manually or register it yourself.

## Menu Projects

For projects using `blueprint-menu`, initialize the menu module before component scanning when commands inject `MenuService`.

```java
Services.register(PacketEventsAPI.class, PacketEvents.getAPI());
BlueprintMenu.init();
Blueprint.register(this);
```

The explicit `Services.register(...)` line is optional when `BlueprintMenu.init(PacketEvents.getAPI())` is used.

```java
BlueprintMenu.init(PacketEvents.getAPI());
Blueprint.register(this);
```
