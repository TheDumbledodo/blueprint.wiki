# Commands

Blueprint creates an ACF command manager for each platform:

- `PaperCommandManager` in `blueprint-paper`
- `VelocityCommandManager` in `blueprint-velocity`

Command classes are normal components. Inject the manager, then call `registerCommand(this)` in the constructor.

## Paper Command

```java
@BlueprintComponent
@CommandAlias("minigame")
@CommandPermission("minigame.command.use")
public final class MinigameCommand extends BaseCommand {

    private final MessagesConfig messagesConfig;
    private final SettingsConfig settingsConfig;

    public DonofaCommand(PaperCommandManager commandManager,
                         MessagesConfig messagesConfig,
                         SettingsConfig settingsConfig) {
        this.messagesConfig = messagesConfig;
        this.settingsConfig = settingsConfig;

        commandManager.registerCommand(this);
    }

    @Subcommand("reload")
    @CommandPermission("minigame.reload.use")
    public void reload(CommandSender sender) {
        messagesConfig.reload();
        settingsConfig.reload();

        sender.sendMessage(Text.translate(messagesConfig.getReloadedPlugin()));
    }
}
```

## Velocity Command

```java
@BlueprintComponent
@CommandAlias("minigame")
public final class MinigameCommand extends BaseCommand {

    private final MinigameQueueController queueController;
    private final MessagesConfig messagesConfig;

    public MinigameCommand(VelocityCommandManager commandManager,
                           MinigameQueueController queueController,
                           MessagesConfig messagesConfig) {
        this.queueController = queueController;
        this.messagesConfig = messagesConfig;

        commandManager.registerCommand(this);
    }

    @Subcommand("leave")
    @CommandPermission("minigame.use.leave")
    public void leave(Player player) {
        queueController.leave(player);
    }
}
```

## Command Manager Setup Component

For locale messages, completions, and shared ACF setup, create a separate component. Commands can depend on it if they must run after the setup.

```java
@BlueprintComponent
public final class CommandHandler {

    public CommandHandler(VelocityCommandManager manager,
                          MinigameRegistry registry,
                          MessagesConfig messages) {
        manager.getCommandCompletions()
                .registerAsyncCompletion("minigames", context -> registry.getMinigames());

        manager.getLocales().addMessage(Locale.ENGLISH, MessageKeys.PERMISSION_DENIED, messages.getNoPermission());
    }
}
```

```java
public MinigameCommand(VelocityCommandManager commandManager,
                       CommandHandler ignored,
                       MinigameQueueController queueController) {
    commandManager.registerCommand(this);
}
```

The `ignored` parameter is only there to force construction order.
