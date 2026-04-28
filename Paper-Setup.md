# Paper Setup

Use `blueprint-paper` in Paper plugins. It registers the plugin instance, the ACF `PaperCommandManager`, Bukkit listener components, and config support.

## Main Class

```java
package dev.example.myplugin;

import com.github.dumbledodo.blueprint.BlueprintModule;
import io.github.dumbledodo.blueprint.Blueprint;
import org.bukkit.plugin.java.JavaPlugin;

public final class MyPlugin extends JavaPlugin implements BlueprintModule {

    @Override
    public void onEnable() {
        Blueprint.register(this);
    }
}
```

`BlueprintModule` is just a marker interface. Implementing it lets other components depend on the main module type when they need it.

## What Is Registered

The Paper bootstrap registers these services before components are loaded:

| Type | Value |
| --- | --- |
| your plugin class | the plugin instance |
| `Plugin` | the plugin instance |
| `BlueprintModule` | the plugin instance |
| `PaperCommandManager` | a new ACF command manager |

Any extra objects passed to `Blueprint.register(this, ...)` are also registered before scanning.

## Listener Components

Paper components that implement Bukkit `Listener` are registered automatically.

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

You do not need to call `Bukkit.getPluginManager().registerEvents(...)` for a listener component.

## Commands

Inject `PaperCommandManager` and register the command in the constructor:

```java
@BlueprintComponent
@CommandAlias("example")
public final class ExampleCommand extends BaseCommand {

    public ExampleCommand(PaperCommandManager commandManager) {
        commandManager.registerCommand(this);
    }
}
```

See [[Commands]] for a fuller example with reloadable configs.

## Optional Menu Module

Paper no longer initializes menus by default. If the plugin uses menus, add `blueprint-menu` and initialize it before `Blueprint.register(...)` when components need `MenuService` injected.

```java
@Override
public void onEnable() {
    BlueprintMenu.init(PacketEvents.getAPI());
    Blueprint.register(this);
}
```

See [[Menu]] for menu setup and examples.
