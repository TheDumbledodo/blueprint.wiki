# Components and Services

A component is a class Blueprint creates once and keeps in `Services`.

## Make A Component

```java
@BlueprintComponent
public final class ShopService {

    private final SettingsConfig settings;

    public ShopService(SettingsConfig settings) {
        this.settings = settings;
    }
}
```

Constructor parameters are filled from `Services`. If a parameter is another component, Blueprint creates it first.

Only classes under your main class's package are scanned.

## Get A Service Anywhere

```java
ShopService shop = Services.loadIfPresent(ShopService.class);
```

Returns the existing instance, or creates it if it's a component.

## Register Your Own Objects

```java
Services.register(UserRepository.class, new MongoUserRepository());
Blueprint.register(this);
```

Register before the components that need it are created.

## Rules

- Components need a public constructor (the first one is used).
- Every component is a singleton.
- Two components that need each other fail with `Circular dependency: A -> B -> A`.
- `Blueprint.unregister()` clears everything.
