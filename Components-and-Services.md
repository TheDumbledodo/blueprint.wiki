# Components and Services

Blueprint components are simple Java classes that are created once and stored in `Services`.

## Mark A Component

```java
@BlueprintComponent
public final class DonateService {

    private final Set<Integer> handledDonations = new HashSet<>();

    public boolean hasBeenHandled(int id) {
        return handledDonations.contains(id);
    }
}
```

Blueprint scans from the package of the main plugin class. If the plugin class is in `dev.example.myplugin`, only classes under `dev.example.myplugin` are scanned automatically.

## Constructor Injection

Use constructor parameters for dependencies. Blueprint resolves each parameter from `Services` first. If the parameter type is another `@BlueprintComponent`, Blueprint creates that component too.

```java
@BlueprintComponent
public final class ActionService {

    private final Plugin plugin;
    private final SettingsConfig settings;

    public ActionService(Plugin plugin, SettingsConfig settings) {
        this.plugin = plugin;
        this.settings = settings;
    }
}
```

The Paper module registers `Plugin`; the Velocity module registers `ProxyServer` and `Logger`. Your own components are registered after they are created.

## Load A Component On Demand

Use `Services.loadIfPresent(...)` when you want the component now, but do not want to wire it through the current constructor.

```java
RedisPacketService redis = Services.loadIfPresent(RedisPacketService.class);
redis.connect();
```

If the service is already registered, the existing instance is returned. If not, Blueprint tries to create it with constructor injection.

## Register External Objects

Register objects before they are needed by components.

```java
Services.register(ApiClient.class, apiClient);
Blueprint.register(this);
```

or pass objects into the Paper bootstrap:

```java
Blueprint.register(this, apiClient);
```

Use explicit type registration when the object should be looked up by an interface or parent type.

```java
Services.register(UserRepository.class, new MongoUserRepository());
```

## Manual Component Creation

`BlueprintLoader.createComponentInstance(...)` can create a class even when it is not annotated or auto-scanned. This is useful for shared config classes that live in a common module.

```java
public final class MongoAdapter {

    public MongoAdapter() throws Exception {
        MongoSettings settings = BlueprintLoader.createComponentInstance(MongoSettings.class);
    }
}
```

## Rules To Keep In Mind

- Components need a public constructor.
- The first public constructor returned by reflection is used.
- Constructor parameters must already be registered or be creatable components.
- Components are singletons in the `Services` registry.
- The scanner only scans under the main plugin package.
