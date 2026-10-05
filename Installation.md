# Installation

## Repositories

```kotlin
repositories {
    mavenCentral()
    mavenLocal()

    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://repo.codemc.io/repository/maven-releases/")
}
```

## Dependency

Pick your platform:

```kotlin
dependencies {
    implementation("com.github.thedumbledodo:blueprint-paper:0.2")
    // or
    implementation("com.github.thedumbledodo:blueprint-velocity:0.2")
}
```

The platform module already includes the API, helpers, configs and commands.

Menus are separate. Add only the one you use:

```kotlin
dependencies {
    implementation("com.github.thedumbledodo:blueprint-packet-menu:0.2") // needs PacketEvents
    implementation("com.github.thedumbledodo:blueprint-bukkit-menu:0.2")
}
```

## Notes

- Adventure isn't shaded. Paper and Velocity provide it.
- Gson isn't shaded either. Paper and Velocity provide it.
- To use a local build, run `./gradlew publishToMavenLocal` in the Blueprint project.
