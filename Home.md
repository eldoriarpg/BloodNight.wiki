## Welcome to the Blood Night wiki!

### We have a [Setup Guide](Getting-started), if you want to go straight ahead.

### Please check the [FAQ](FAQ) before asking a question.

A list of Features can be found on our **[feature page](features)**.

This wiki contains a lot of useful information regarding the configuration and behavior of Blood Night.\

Take a look at our **[Configuration page](Configuration)** for a detailed walkthough of the config file.**

The **[Preconfigured Mobs](Preconfigured-Mobs)** helps you with a quick start.

If you want to contribute and add your own Special Mob look **[here](Create-a-Special-Mob)**.

If you want a overview about the current implemented Mobs look **[here](Special-Mobs)**.

## Blood Night as Dependency

![Sonatype Nexus (Releases)](https://img.shields.io/nexus/maven-releases/de.eldoria/bloodnight-api?label=Release&logo=Release&server=https%3A%2F%2Feldonexus.de&style=for-the-badge)
![Sonatype Nexus (Development)](https://img.shields.io/nexus/maven-dev/de.eldoria/bloodnight-api?label=DEV&logo=Release&server=https%3A%2F%2Feldonexus.de&style=for-the-badge)
![Sonatype Nexus (Snapshots)](https://img.shields.io/nexus/s/de.eldoria/bloodnight-api?color=orange&label=Snapshot&server=https%3A%2F%2Feldonexus.de&style=for-the-badge)
# Dependency
Gradle
``` kotlin
repositories {
    maven("https://eldonexus.de/repository/maven-public")
}

dependencies {
    implementation("de.eldoria", "bloodnight-api", "version")
}
```

Maven
``` xml
<repository>
    <id>EldoNexus</id>
    <url>https://eldonexus.de/repository/maven-public/</url>
</repository>

<dependency>
    <groupId>de.eldoria</groupId>
    <artifactId>bloodnight-api</artifactId>
    <version>version</version>
</dependency>
```