# Installation

Blueprint publishes one artifact per module. Pick the platform module for the plugin you are building, and add optional modules only when you use them.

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

Use the small modules directly in shared modules that do not run on Paper or Velocity:

```kotlin
dependencies {
    compileOnly("com.github.dumbledodo:blueprint-api:0.1")
    compileOnly("com.github.dumbledodo:blueprint-configuration:0.1")
    compileOnly("com.github.dumbledodo:blueprint-helper:0.1")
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

```toml
[versions]
blueprint = "0.1"

[libraries]
blueprint-api = { group = "com.github.dumbledodo", name = "blueprint-api", version.ref = "blueprint" }
blueprint-configuration = { group = "com.github.dumbledodo", name = "blueprint-configuration", version.ref = "blueprint" }
blueprint-helper = { group = "com.github.dumbledodo", name = "blueprint-helper", version.ref = "blueprint" }
blueprint-paper = { group = "com.github.dumbledodo", name = "blueprint-paper", version.ref = "blueprint" }
blueprint-velocity = { group = "com.github.dumbledodo", name = "blueprint-velocity", version.ref = "blueprint" }
blueprint-menu = { group = "com.github.dumbledodo", name = "blueprint-menu", version.ref = "blueprint" }
```

Then use it like this:

```kotlin
dependencies {
    implementation(libs.blueprint.paper)
}
```

or:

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
