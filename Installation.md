# Installation

Blueprint publishes one artifact per module. Pick the platform module for the plugin you are building.

## Repositories

For local development, `mavenLocal()` is enough after publishing Blueprint locally. Keep the Paper, ACF, and CodeMC repositories because the platform modules and menu module use those APIs.

```kotlin
repositories {
    mavenCentral()
    mavenLocal()

    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://repo.aikar.co/content/groups/aikar/")
    maven("https://repo.codemc.io/repository/maven-releases/")
}
```

## Direct Gradle Dependencies

```kotlin
dependencies {
    implementation("com.github.dumbledodo:blueprint-paper:0.1")
}
```

```kotlin
dependencies {
    implementation("com.github.dumbledodo:blueprint-velocity:0.1")
}
```

Add the menu module only when the project uses Blueprint menus:

```kotlin
dependencies {
    implementation("com.github.dumbledodo:blueprint-menu:0.1")
}
```

The menu module is PacketEvents-based. Your plugin still needs PacketEvents available at runtime.

## Version Catalog Example

```kotlin
dependencies {
    implementation(libs.blueprint.velocity)
}
```

## Local Publishing

From the Blueprint project:

```bash
./gradlew publishToMavenLocal
```

Then build the consuming plugin with `mavenLocal()` enabled.
