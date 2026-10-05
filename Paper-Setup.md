# Paper Setup

## Main Class

```java
public final class MyPlugin extends JavaPlugin implements BlueprintModule {

    @Override
    public void onEnable() {
        Blueprint.register(this);
    }

    @Override
    public void onDisable() {
        Blueprint.unregister();
    }
}
```

`Blueprint.register(this, apiClient, ...)` also registers any extra objects you pass.

## Ready To Inject

`Plugin`, your plugin class, `BlueprintModule`, `PaperCommandManager` and `BlueprintConfiguration`.

## Listeners

Components that implement `Listener` are registered for you:

```java
@BlueprintComponent
@RequiredArgsConstructor
public final class JoinListener implements Listener {

    private final PlayerService playerService;

    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        playerService.load(event.getPlayer().getUniqueId());
    }
}
```

## Commands

Components that extend `BaseCommand` are registered for you. Don't add them to `plugin.yml`. See [[Commands]].

## Menus

Initialize the menu module before `Blueprint.register(...)`:

```java
BlueprintBukkitMenu.init(this);
Blueprint.register(this);
```

See [[Menu]].
