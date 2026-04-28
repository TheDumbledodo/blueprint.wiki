# Configuration

Blueprint configuration is built on [ConfigLib](https://github.com/Exlll/ConfigLib). Config classes extend `AbstractConfig`; auto-loaded config classes should also use `@BlueprintComponent` and ConfigLib's `@Configuration`.

## Basic Config

```java
@Getter
@BlueprintComponent
@Configuration
public final class MessagesConfig extends AbstractConfig {

    public MessagesConfig() {
        super("messages.yml");
    }

    public String reloadedPlugin = "<#43C9FA>Successfully reloaded plugin!";
    public String noPermission = "<#FF0000>You do not have permission.";
}
```

When `Blueprint.register(...)` runs, this creates or updates:

```text
plugins/MyPlugin/messages.yml
```

on Paper, or the plugin data directory on Velocity.

## Config With Objects

ConfigLib can handle normal nested objects. A practical pattern is to keep a map or list in the config and let ConfigLib serialize the model classes.

```java
@Getter
@BlueprintComponent
@Configuration
public final class SettingsConfig extends AbstractConfig {

    public SettingsConfig() {
        super("settings.yml");
    }

    public int callSeconds = 5;
    public Map<String, ScriptContext> tokensToContext = new HashMap<>();
}
```

## Paper Type Support

`blueprint-paper` adds serializers for common Bukkit types, including:

- `Location`
- `Vector`
- `BlockVector`
- `ItemStack`
- `Color`
- `PotionEffect`
- `FireworkEffect`
- `Pattern`
- `AttributeModifier`
- `BoundingBox`
- `SpawnRule`

Use `blueprint-paper` when the config needs these Bukkit values.

## Reload

Call `reload()` on the registered config instance:

```java
@Subcommand("reload")
public void reload(CommandSender sender) {
    messagesConfig.reload();
    settingsConfig.reload();

    sender.sendMessage(Text.translate(messagesConfig.getReloadedPlugin()));
}
```

`reload()` updates the file, reads it, copies non-final and non-transient fields into the current instance, and registers the fresh config object in `Services`.

## Save

Call `save()` when runtime changes should be written back.

```java
@Override
public void onDisable() {
    Services.getService(DonatesConfig.class).save();
}
```