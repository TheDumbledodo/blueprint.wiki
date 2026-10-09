# Commands

Commands are built on Brigadier, so players get real tab completion. Write them with annotations or with `CommandBuilder`. Both work on Paper and Velocity.

## Annotations

```java
@BlueprintComponent
@Command("minigame|mg")
@CommandPermission("minigame.use")
public final class MinigameCommand extends BaseCommand {

    private final MessagesConfig messages;

    public MinigameCommand(MessagesConfig messages) {
        this.messages = messages;
    }

    @Default
    public void help(CommandSender sender) {
        sender.sendMessage(Text.translate("<gray>/minigame join <arena>"));
    }

    @Subcommand("join|j")
    @CommandCompletion("@arenas")
    public void join(Player player, String arena, @OptionalArg @Range(min = 1, max = 4) Integer team) {
        // ...
    }

    @Subcommand("reload")
    @CommandPermission("minigame.reload")
    public void reload(CommandSender sender) {
        Configs.reload(messages);
    }
}
```

That's it. Components that extend `BaseCommand` are registered automatically.

The first parameter is the sender. Use `Player` to make the command player-only, or `ConsoleCommandSender` to make it console-only.

| Annotation | Does |
| --- | --- |
| `@Command("name\|alias")` | root command and aliases |
| `@Subcommand("team add")` | subcommand path, `\|` for aliases |
| `@Default` | runs when no subcommand is given; on a parameter, `@Default("5")` is its default value |
| `@OptionalArg` | the parameter can be left out (only after the required ones) |
| `@CommandPermission("...")` | permission (can be repeated) |
| `@Requires("staff")` | custom check, see below |
| `@CommandCompletion("@arenas")` | completions per parameter: `@id`, `a\|b\|c` or `@nothing` |
| `@Join` | the last `String` takes the rest of the input |
| `@Range(min, max)` | number limits, checked while typing |
| `@Name("arena")` | argument name shown in tab completion |
| `@Description("...")` | shown in `/help` on Paper |

### Argument Names

Java throws away parameter names when it compiles, so Blueprint would only see `arg0`, `arg1`. Blueprint's own build turns on `-parameters` to keep them. In your plugin, either do the same:

```kotlin
tasks.withType<JavaCompile> {
    options.compilerArgs.add("-parameters")
}
```

or use `@Name`. Without either, the type is used as the name (`<string>`, `<int>`). It only changes what players see in tab completion.

## Builder

```java
@BlueprintComponent
public final class SpawnCommand {

    private static final Argument<Player> TARGET = Argument.of("target", Player.class);

    public SpawnCommand(PaperCommandManager commandManager, SpawnService spawn) {
        commandManager.register(CommandBuilder.of("spawn")
                .permission("example.spawn")
                .executes(context -> spawn.teleport(context.getSender(Player.class)))
                .subcommand(CommandBuilder.of("other")
                        .argument(TARGET)
                        .executes(context -> spawn.teleport(context.get(TARGET)))));
    }
}
```

- `optional(argument)` adds an optional argument.
- `context.reply("<green>Done")` sends MiniMessage text.

## Arguments

Built in: `String`, numbers, `boolean`, `UUID` and enums. Paper adds `Player`, `OfflinePlayer` and `World`. Velocity adds `Player` and `RegisteredServer`.

Your own type:

```java
public final class ArenaParser implements ArgumentParser<Arena> {

    @Override
    public ArgumentType<?> getNativeType() {
        return StringArgumentType.word();
    }

    @Override
    public Arena parse(CommandActor actor, Object input) {
        return arenas.find((String) input).orElseThrow(() -> new CommandException("<red>Unknown arena."));
    }

    @Override
    public Collection<String> suggest(CommandActor actor, String input) {
        return arenas.getNames();
    }
}
```

## Setup

Register parsers, completions and checks in any component:

```java
commandManager.registerParser(Arena.class, new ArenaParser(arenas));
commandManager.registerCompletion("arenas", arenas::getNames);
commandManager.registerRequirement("staff", actor -> staff.isStaff(actor));
```

## Permissions

| Need | Annotation | Builder |
| --- | --- | --- |
| Fixed | `@CommandPermission("minigame.reload")` | `.permission("minigame.reload")` |
| Changes at runtime | | `.permission(settings::getAdminPermission)` |
| Any check | `@Requires("staff")` | `.requires(actor -> ...)` |
| Per argument | `@CommandPermission("minigame.join.{arena}")` | `.argumentPermission(context -> ...)` |

Players don't see commands they can't use. `commandManager.setHideUnpermitted(false)` shows them and sends the no-permission message instead.

## Messages

`CommandMessages` is an interface with a getter for each message. Let your messages config implement it, and Lombok's `@Getter` replaces the defaults for the messages it declares:

```java
@Getter
@Configuration("messages.yml")
public class MessagesConfig implements CommandMessages {

    public String noPermission = "<red>You can't do that!";
    public String playerNotFound = "<red>That player isn't online.";
}
```

```java
commandManager.setMessages(messagesConfig);
```

Messages the config doesn't declare keep the defaults below.

| Key | Sent when | Default |
| --- | --- | --- |
| `playerOnlyCommand` | console runs a player command | This can only be done as a player! |
| `consoleOnlyCommand` | player runs a console command | This can only be done from the console! |
| `noPermission` | missing permission | No permission to execute this command. |
| `invalidSyntax` | arguments are missing | Invalid command syntax! |
| `unknownCommand` | subcommand doesn't exist | There is no command like that. |
| `playerNotFound` | player isn't online | Player not found! |
| `commandError` | the command threw an exception | An error occurred while executing this command! |

There are also `invalidArgument`, `invalidChoice` and `notFound` for your own parsers. Built-in number arguments are checked by Brigadier, which marks bad numbers red while the player types.

To send your own error from a command:

```java
throw new CommandException("<red>The arena is full.");
```

## Notes

- Paper 26.2 or newer.
- Register commands during startup.
- On Velocity, custom argument types are checked when the command runs, not while typing.
