# Helpers

The helper module contains small utilities used across Paper, Velocity, and shared modules.

## Text

`Text` uses [Adventure](https://github.com/PaperMC/adventure) MiniMessage.

```java
Component message = Text.translate("<green>Saved <white>" + amount + "</white> items.");
sender.sendMessage(message);
```

Convert MiniMessage to a legacy section string:

```java
String legacy = Text.translateToLegacyString("<red>Error");
```

Convert a component back to MiniMessage:

```java
String mini = Text.translateToMiniMessage(component);
```

Translate a list:

```java
List<Component> lore = Text.translate(List.of(
        "<gray>Line one",
        "<yellow>Line two"
));
```

## SmallCaps

```java
String display = SmallCaps.translate("bedwars 01");
```

This is useful for compact labels in boss bars, scoreboards, and menu titles.

## RandomUtil

```java
int amount = RandomUtil.nextInt(1, 5);
double chance = RandomUtil.nextDouble();
String map = RandomUtil.getRandomElement(maps);

if (RandomUtil.hasChance(0.25)) {
    // 25 percent chance
}
```

`getRandomElement(...)` supports lists, sets, and arrays. It returns `null` for empty inputs.

## TimeUtil

```java
long secondsUntilNoon = TimeUtil.getRemainingSecondsUntil(12 * 60 * 60);
String shortText = TimeUtil.toString(3661);        // 1 hour
String longText = TimeUtil.toString(3661, false); // 1 hour 1 minute 1 second
```

By default, weeks are ignored when formatting durations.

## Pair

```java
Pair<String, Integer> pair = new Pair<>("kills", 10);
```

`Pair` is a mutable key/value holder with Lombok-generated getters, setters, constructors, and equality.

## Paper ItemBuilder

`blueprint-paper` includes a Bukkit `ItemBuilder`.

```java
ItemStack item = ItemBuilder.from(Material.DIAMOND_SWORD)
        .name("<aqua>Duel Sword")
        .lore("<gray>Sharp and simple")
        .unbreakable(true)
        .enchantment(Enchantment.SHARPNESS, 3)
        .flags(ItemFlag.HIDE_ATTRIBUTES)
        .build();
```

It supports common Bukkit item metadata such as:

- display name and lore
- enchantments and item flags
- custom model data
- persistent data
- potion effects and colors
- skull owners
- firework metadata
- armor trim
- shulker box contents

## Menu ItemBuilder

`blueprint-menu` has a separate PacketEvents item builder.

```java
ItemStack item = io.github.dumbledodo.blueprint.item.ItemBuilder.of(ItemTypes.CHEST)
        .name("<green>Open")
        .lore("<gray>Click to open")
        .glint(true)
        .build();
```

Use this builder for Blueprint packet menus. Use the Paper builder for Bukkit inventories and Bukkit item handling.
