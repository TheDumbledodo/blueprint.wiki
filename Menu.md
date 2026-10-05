# Menu

Two menu types share the same API:

| Module | Class | Works on |
| --- | --- | --- |
| `blueprint-bukkit-menu` | `BukkitMenu` | Paper (real inventories) |
| `blueprint-packet-menu` | `PacketMenu` | Paper and Velocity (fake windows through PacketEvents) |

## Setup

Call this once, before `Blueprint.register(...)`:

```java
BlueprintBukkitMenu.init(this);
// or
BlueprintPacketMenu.init(PacketEvents.getAPI());
```

Packet menu clicks arrive on a network thread. If your click code calls the Bukkit API, pass the main thread: `BlueprintPacketMenu.init(api, task -> Bukkit.getScheduler().runTask(this, task))`.

## Make A Menu

Build a menu whenever you need one, so the title and items can depend on the player:

```java
public void openShop(Player player) {
    BukkitMenu.builder()
            .rows(3)
            .title("<gray>Shop - " + player.getName())
            .fillBorder(glass)
            .item(13, diamond)
            .onClick(13, click -> shopService.buy(click.player()))
            .onClose(shopService::save)
            .build()
            .open(player);
}
```

`PacketMenu.builder()` works the same way. Open a packet menu with `menu.open(user)` or `menu.openFor(player)`.

You can also extend `BukkitMenu` or `PacketMenu` if you prefer a class per menu.

## Items And Clicks

Items and click actions are separate. Setting an item never changes the action on that slot, and the other way around.

```java
setItem(13, diamond);
onClick(13, click -> shop.buy(click.player()));

setItem(Slots.of(1, 2, 4, 5), upgradeIcon);
onClick(Slots.of(1, 2, 4, 5), click -> openUpgrades(click.player()));
```

| Method | Does |
| --- | --- |
| `setItem(slots, item)` | shows an item |
| `removeItem(slots)` | removes the item |
| `onClick(slots, click -> ...)` | runs when one of the slots is clicked |
| `removeClick(slots)` | removes the action |
| `onAnyClick(click -> ...)` | runs on every click, before the slot action |
| `onOpen` / `onClose` | runs when someone opens or closes the menu |
| `clear()` | removes all items and actions |

`slots` can be one slot, `Slots.of(1, 2, 3)`, `Slots.range(9, 17)`, `getRow(1)`, `getColumn(0)` or a layout symbol.

Fill helpers: `fill`, `fillEmpty`, `fillBorder`, `fillRow`, `fillColumn`.

## Cooldowns

```java
onClick(11, click -> {
    if (!click.cooldown(Duration.ofSeconds(2))) {
        click.player().sendMessage(Text.translate("<red>Wait <time>s.",
                Placeholder.unparsed("time", String.valueOf(click.remainingCooldown().toSeconds() + 1))));
        return;
    }
    rewards.claim(click.player());
});
```

- `click.cooldown(duration)` returns `false` while the player is still on cooldown.
- `click.remainingCooldown()` returns the time left.
- The cooldown belongs to the action, so slots sharing one `onClick` share one cooldown.

## Refreshing Items

Put the code that updates items in `onRefresh`:

```java
onRefresh(menu -> menu.setItem(4, timerItem(timer.getRemaining())));
setRefresh(Duration.ofSeconds(1));
```

In a subclass, override `refreshItems()` instead.

It runs:

- when the menu opens,
- on the `setRefresh` timer, only while someone is looking,
- whenever you call `menu.refresh()`, for example from an event or a click.

A refresh that sets nothing sends nothing.

## Sending

You decide how changes reach the player:

| Call | Sends |
| --- | --- |
| `setItem(slot, item)` | that slot, right away |
| `setItems(() -> ...)` | every slot changed inside, once at the end |
| `update(() -> ...)` | the whole window once, after the changes |
| `update()` | the whole window again |

```java
onRefresh(menu -> menu.setItems(() -> {
    menu.setItem(4, timerItem());
    menu.setItem(22, statusItem());
}));
```

Use `setItems` for a few slots, and `update(...)` when most of the menu changes. Calls that change many slots at once (`fill...`, `setItem(Slots, ...)`, `clear()`, turning a page) send their slots together.

## Pagination

```java
Pagination<ShopItem> pages = paginate(Slots.range(10, 16), shopService.getItems(),
        item -> item.getIcon(),
        (click, item) -> shopService.buy(click.player(), item));

setPreviousPage(pages, 18, previousItem);
setNextPage(pages, 26, nextItem);
```

- The previous and next buttons hide on the first and last page. Pass a fourth argument to show a placeholder instead.
- `pages.setPage(3)`, `pages.next()`, `pages.previous()`, `pages.getPage()`, `pages.getMaxPage()`.
- `pages.setEntries(newList)` swaps the list.
- `pages.onPageChange(current -> ...)` runs after every page change.
- One menu can have several paginations, each with its own buttons. They can't share slots.

## Layouts

Layouts are optional. They let you use symbols instead of slot numbers:

```java
setLayout(MenuLayout.of(
        "#########",
        "#xxxxxxx#",
        "###<#>###"));

setItem('#', filler);

Pagination<ShopItem> pages = paginate('x', items, ShopItem::getIcon, (click, item) -> buy(click, item));
setPreviousPage(pages, '<', previousItem);
setNextPage(pages, '>', nextItem);
```

## Bukkit Menus Only

- One `BukkitMenu` is one inventory. Build one per player for personal menus.
- `setInteractive(slot, true)` lets players put items in and take them out of that slot.
- `BukkitMenu.getOpenMenu(player)` returns the menu a player has open.

## Packet Menus Only

- `setPlayerItem(index, item)` shows items in the player inventory area (0-35).
- `setMirrorPlayerInventory(true)` shows the player's real inventory there.
- Needs 1.16+ clients.

## Clicks

`click.buttonType()` tells you how the player clicked: `LEFT`, `RIGHT`, `SHIFT_LEFT`, `SHIFT_RIGHT`, `MIDDLE`, `NUMBER_KEY`, `DOUBLE_CLICK`, `SWAP_OFFHAND`, `DROP`, `CONTROL_DROP` or `UNKNOWN`.

Slots start at 0 in the top-left corner.
