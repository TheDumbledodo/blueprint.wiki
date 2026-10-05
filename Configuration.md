# Configuration

A config is a class with `@Configuration` and fields with default values. Blueprint creates the file, fills in missing keys and loads it at startup.

## Basic Config

```java
@Getter
@Configuration("messages.yml")
@Comment("Messages sent by the plugin, MiniMessage is supported.")
public final class MessagesConfig {

    @Comment("Sent after /minigame reload")
    public String reloadedPlugin = "<#43C9FA>Successfully reloaded plugin!";
    public String noPermission = "<#FF0000>You do not have permission.";
}
```

Creates `plugins/MyPlugin/messages.yml`:

```yaml
# Messages sent by the plugin, MiniMessage is supported.

# Sent after /minigame reload
reloadedPlugin: <#43C9FA>Successfully reloaded plugin!
noPermission: <#FF0000>You do not have permission.
```

`@Configuration` also makes the class a component, so you can inject it anywhere.

- Subfolder: `@Configuration(value = "arena.yml", path = "arenas")`
- JSON: `@Configuration("stats.json")` (`@Comment` is ignored there)

## Reload And Save

```java
Configs.reload(messagesConfig);
Configs.save(messagesConfig);
```

`reload` updates the same object, so everyone holding it sees the new values. Missing keys get their default, and removed fields disappear from the file.

## Sections

Any class with a no-arg constructor, or a record, becomes a section:

```java
public ArenaSection arena = new ArenaSection();
public Map<String, ArenaSection> arenas = new LinkedHashMap<>();
public Reward reward = new Reward("diamond", 3);
```

## Supported Types

- `String`, numbers, `boolean`, `char`, enums
- `UUID`, `BigInteger`, `BigDecimal`
- `List`, `Set`, arrays, `Map`
- records and classes with a no-arg constructor
- `Message` and Adventure `Component` (stored as MiniMessage)
- on Paper: `Location`, `ItemStack`, `Vector` and every other `ConfigurationSerializable`, plus enchantments, potion effect types and sounds

`static` and `transient` fields are skipped. `final` fields are written but never read.

## Messages

`Message` parses the MiniMessage text once instead of on every send:

```java
public Message joined = Message.of("<gray>Welcome <white><player>");
```

```java
player.sendMessage(messages.getJoined().component(Placeholder.unparsed("player", player.getName())));
```

## Errors

A broken file is never overwritten. The error tells you where:

```text
messages.yml -> arena.countdown: expected a number but got "ten"
```

## Custom Serializers

```java
public final class DurationSerializer implements Serializer<Duration, String> {

    @Override
    public String serialize(Duration element) {
        return element.toString();
    }

    @Override
    public Duration deserialize(String element) {
        return Duration.parse(element);
    }
}
```

Register it when you build your own `BlueprintConfiguration`:

```java
BlueprintConfiguration.builder()
        .configDirectory(dataFolder)
        .properties(ConfigProperties.builder()
                .serializer(Duration.class, new DurationSerializer())
                .build())
        .format(new YamlFormat())
        .build()
        .install();
```

A serializer for an interface or abstract class also handles every subtype. A serializer for a normal class only handles that exact class.

Other options on `ConfigProperties`: `nameFormatter(NameFormatter.LOWER_KEBAB)` for `max-players` style keys, and `inputNulls` / `outputNulls`.
