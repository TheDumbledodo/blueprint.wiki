# Helpers

## Text

MiniMessage made short. Every call parses the text, so keep messages you send often as a `Message` or a `Component` field instead of translating them again each time.

```java
Component message = Text.translate("<green>Saved.");
```

Use placeholders instead of joining strings, so player text can't inject tags:

```java
Text.translate("<green>Saved <white><amount></white> items.", Placeholder.unparsed("amount", String.valueOf(amount)));
```

| Method | Does |
| --- | --- |
| `Text.translateUntrusted(input)` | for player text: only colors and decorations |
| `Text.escape(input)` | shows every tag as plain text |
| `Text.translateToLegacyString(...)` | `§` colored string |
| `Text.translateToMiniMessage(component)` | component back to MiniMessage |
| `Text.translate(List<String>)` | list of lines, e.g. lore |

Tip: never parse MiniMessage every tick for scoreboards or action bars. Parse once and reuse the `Component`.

## Message

Keeps the text and the parsed component together. Good for config values.

```java
public Message joined = Message.of("<gray>Welcome <white><player>");
```

```java
player.sendMessage(messages.getJoined().component(Placeholder.unparsed("player", player.getName())));
```

## SmallCaps

```java
String label = SmallCaps.translate("bedwars 01");
```

## RandomUtil

```java
RandomUtil.nextInt(1, 5);
RandomUtil.hasChance(0.25);
RandomUtil.getRandomElement(maps); // null when empty
```

## TimeUtil

```java
TimeUtil.toString(3661);        // 1 hour
TimeUtil.toString(3661, false); // 1 hour 1 minute 1 second
TimeUtil.getRemainingSecondsUntil(12 * 60 * 60);
```

## Pair

```java
Pair<String, Integer> pair = new Pair<>("kills", 10);
```

## ItemBuilder (Paper)

```java
ItemStack item = ItemBuilder.from(Material.DIAMOND_SWORD)
        .name("<aqua>Duel Sword")
        .lore("<gray>Sharp and simple")
        .enchantment(Enchantment.SHARPNESS, 3)
        .flags(ItemFlag.HIDE_ATTRIBUTES)
        .build();
```

A builder can be a template. Fill it when building:

```java
ItemBuilder template = ItemBuilder.from(Material.PAPER).name("<yellow><arena>");

ItemStack item = template.build(Placeholder.unparsed("arena", arena.getName()));
```

It also handles custom model data, persistent data, potions, skulls, fireworks, armor trims and shulker contents.

## ItemBuilder (Packet Menus)

`blueprint-packet-menu` has its own builder for PacketEvents items:

```java
ItemStack item = com.github.thedumbledodo.blueprint.menu.packet.item.ItemBuilder.of(ItemTypes.CHEST)
        .name("<green>Open")
        .glint(true)
        .build();
```
