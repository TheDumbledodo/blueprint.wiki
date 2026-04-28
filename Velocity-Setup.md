# Velocity Setup

Use `blueprint-velocity` in Velocity plugins. It registers the plugin instance, `ProxyServer`, `Logger`, the ACF `VelocityCommandManager`, Velocity event subscribers, and config support.

## Main Class

```java
package dev.example.myproxy;

import com.github.dumbledodo.blueprint.BlueprintModule;
import com.google.inject.Inject;
import com.velocitypowered.api.event.Subscribe;
import com.velocitypowered.api.event.proxy.ProxyInitializeEvent;
import com.velocitypowered.api.plugin.Plugin;
import com.velocitypowered.api.plugin.annotation.DataDirectory;
import com.velocitypowered.api.proxy.ProxyServer;
import io.github.dumbledodo.blueprint.Blueprint;
import org.slf4j.Logger;

import java.nio.file.Path;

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

## What Is Registered

The Velocity bootstrap registers these services before components are loaded:

| Type | Value |
| --- | --- |
| your plugin class | the plugin instance |
| `BlueprintModule` | the plugin instance |
| `ProxyServer` | the proxy server |
| `Logger` | the plugin logger |
| `VelocityCommandManager` | a new ACF command manager |

## Event Components

If a component has a public method annotated with Velocity `@Subscribe`, Blueprint registers that component with the Velocity event manager.

```java
@BlueprintComponent
public final class PlayerListener {

    private final PlayerService playerService;

    public PlayerListener(PlayerService playerService) {
        this.playerService = playerService;
    }

    @Subscribe
    public void onPostLogin(PostLoginEvent event) {
        playerService.load(event.getPlayer().getUniqueId());
    }
}
```

## Commands

Inject `VelocityCommandManager` and register the command in the constructor:

```java
@BlueprintComponent
@CommandAlias("queue")
public final class QueueCommand extends BaseCommand {

    public QueueCommand(VelocityCommandManager commandManager) {
        commandManager.registerCommand(this);
    }
}
```

## Shutdown

Blueprint does not own your external connections. Close them from the platform shutdown event.

```java
@Subscribe
public void onProxyShutdown(ProxyShutdownEvent event) {
    Services.loadIfPresent(RedisPacketService.class).close();
}
```
