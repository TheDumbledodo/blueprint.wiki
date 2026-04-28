# Menu

`blueprint-menu` is optional. Add it only to projects that need PacketEvents inventory menus.

The Paper and Velocity modules do not initialize it by default.

## Dependency

```kotlin
dependencies {
    implementation("com.github.dumbledodo:blueprint-menu:0.1")
}
```

Your server or proxy must also have PacketEvents available at runtime.

## Initialize

Call `BlueprintMenu.init(...)` before `Blueprint.register(...)` if any component constructor needs `MenuService`.

```java
@Override
public void onEnable() {
    BlueprintMenu.init(PacketEvents.getAPI());
    Blueprint.register(this);
}
```

You can also use the no-arg method after PacketEvents is ready:

```java
BlueprintMenu.init();
```

Both methods register:

- `PacketEventsAPI`
- `MenuService`
- the internal menu packet listener

The method returns the `MenuService` instance.

## Command Opening A Menu

```java
@BlueprintComponent
@CommandAlias("debug")
public final class DebugCommand extends BaseCommand {

    private final MenuService menuService;

    public DebugCommand(PaperCommandManager commandManager, MenuService menuService) {
        this.menuService = menuService;

        commandManager.registerCommand(this);
    }

    @Subcommand("open")
    public void open(Player player) {
        new DebugMenu(player, menuService);
    }
}
```

## Simple Menu

```java
public final class DebugMenu extends Menu {

    public DebugMenu(Player player, MenuService menuService) {
        super(2, Text.translate("<gray>Debug"));

        setCloseAction(uuid -> player.updateInventory());

        setItem(0, ItemBuilder.of(ItemTypes.CHEST)
                .name("<green>Start")
                .lore("<gray>Click to run")
                .build());

        setButton(0, new Button(click -> {
            ButtonType type = click.buttonType();
            player.sendMessage("Clicked with " + type.name());
        }));

        User user = PacketEvents.getAPI().getPlayerManager().getUser(player);
        menuService.openMenu(user, this);
    }
}
```

## Cooldowns

```java
Button button = new Button(click -> {
    player.sendMessage(Text.translate("<green>Accepted."));
}, new CooldownComponent(2, TimeUnit.SECONDS, (user, remaining) -> {
    player.sendMessage(Text.translate("<red>Wait " + remaining + "ms."));
}));
```

`CooldownComponent` stores its cooldown state on the object. Create separate `CooldownComponent` instances when separate buttons or separate users need independent cooldowns.

## Slot Notes

`Menu(int rows, Component name)` creates a generic chest menu. The internal packet item list includes the opened inventory plus 36 player inventory slots.

For a normal chest menu:

- top inventory slots are `0` through `rows * 9 - 1`
- player inventory slots continue after that

Most menu buttons should live in the top inventory slots.

## Updating Items

Use `MenuService` when changing an item after the menu has been opened.

```java
menuService.updateItem(menu, newItem, 0);
```

For multiple changes:

```java
menuService.updateItems(menu, Map.of(
        0, firstItem,
        1, secondItem
));
```

## Button Types

`ExecuteComponent.buttonType()` can be:

- `LEFT`
- `RIGHT`
- `SHIFT_LEFT`
- `SHIFT_RIGHT`
- `MIDDLE`
- `NUMBER_KEY`
- `DOUBLE_CLICK`
- `SWAP_OFFHAND`
- `DROP`
- `CONTROL_DROP`
- `UNKNOWN`

Use `buttonType.isShiftClick()` when you only care about shift-click behavior.
