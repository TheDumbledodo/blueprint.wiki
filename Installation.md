# Installation

## Repositories

Blueprint is published on [JitPack](https://jitpack.io/#thedumbledodo/blueprint).

```kotlin
repositories {
    mavenCentral()

    maven("https://jitpack.io")
    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://repo.codemc.io/repository/maven-releases/")
}
```

## Dependency

Pick your platform:

```kotlin
dependencies {
    implementation("com.github.thedumbledodo.blueprint:blueprint-paper:v2.0.0")
    // or
    implementation("com.github.thedumbledodo.blueprint:blueprint-velocity:v2.0.0")
}
```

The platform module already includes the API, helpers, configs and commands.

Menus are separate. Add only the one you use:

```kotlin
dependencies {
    implementation("com.github.thedumbledodo.blueprint:blueprint-packet-menu:v2.0.0") // needs PacketEvents
    implementation("com.github.thedumbledodo.blueprint:blueprint-bukkit-menu:v2.0.0")
}
```

## Notes

- Adventure isn't shaded. Paper and Velocity provide it.
- Gson isn't shaded either. Paper and Velocity provide it.
- To use a local build instead, run `./gradlew publishToMavenLocal` in the Blueprint project and add `mavenLocal()`.
