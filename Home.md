# Blueprint

Blueprint wires your plugin for you. You mark classes as components, ask for what you need in the constructor, and Blueprint creates everything at startup.

It's made for Paper and Velocity, but `blueprint-api` works in any Java project.

What you get:

- component scanning and constructor injection
- YAML (with comments) and JSON configs
- Brigadier commands with annotations or a builder
- menus (PacketEvents or Bukkit inventories)
- small helpers for text, time, random values and items

## Example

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
@CommandAlias("admin")
public final class AdminCommand extends BaseCommand {

    private final MessagesConfig messages;

    public AdminCommand(MessagesConfig messages) {
        this.messages = messages;
    }

    @Subcommand("reload")
    public void reload(CommandSender sender) {
        Configs.reload(messages);
        sender.sendMessage(Text.translate(messages.getReloaded()));
    }
}
```

```java
@Getter
@Configuration("messages.yml")
public final class MessagesConfig {

    public String reloaded = "<green>Reloaded.";
}
```

No listener registration, no `plugin.yml` commands, no passing configs around by hand.

## Where To Start

1. [[Installation]]
2. [[Paper Setup]] or [[Velocity Setup]]
3. [[Components and Services]]
4. [[Configuration]]
5. [[Commands]]
6. [[Menu]]

[[Helpers]] and [[Project Patterns]] are reference pages.

## Modules

| Module | For |
| --- | --- |
| `blueprint-api` | components and `Services` |
| `blueprint-helper` | text, messages, time, random |
| `blueprint-configuration` | configs and serializers |
| `blueprint-yaml-configuration` | YAML files |
| `blueprint-json-configuration` | JSON files |
| `blueprint-command` | commands |
| `blueprint-paper` | Paper setup (includes everything above) |
| `blueprint-velocity` | Velocity setup (includes everything above) |
| `blueprint-packet-menu` | PacketEvents menus |
| `blueprint-bukkit-menu` | Bukkit inventory menus |
