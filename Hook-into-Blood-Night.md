# Dependency
Blood Night uses maven as dependency management.

[![](https://jitpack.io/v/de.eldoria/BloodNight.svg)](https://jitpack.io/#de.eldoria/BloodNight)

## Maven

```xml
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
```

```xml
        <dependency>
            <groupId>de.eldoria</groupId>
            <artifactId>BloodNight</artifactId>
            <version>{version}</version>
        </dependency>
```

## Gradle

```css
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```

```css
	dependencies {
	        implementation 'de.eldoria:BloodNight:{version}'
	}
```

# Getting a API Instance
To get a API instance for Blood Night you can get yourself a BloodNightAPI instance.

```java
IBloodNightAPI bloodNightAPI = BloodNight.getBloodNightAPI();
```

This API is a interface which provides basic access to the internal Blood Night Manager instances.\
This API instance will withstand a full reload of the plugin or server and will still be usable.

```java
public interface IBloodNightAPI {
    /**
     * Checks if a blood night is active.
     *
     * @param world world
     *
     * @return true if a blood night is active.
     */
    boolean isBloodNightActive(World world);

    /**
     * Force the next night to be a blood night in a world. This will not set the time in the world.
     *
     * @param world world
     */
    void forceNight(World world);

    /**
     * Cancels a blood night a world if one is active.
     *
     * @param world world
     */
    void cancelNight(World world);

    /**
     * Get all worlds where a blood night is currently active.
     *
     * @return set of worlds.
     */
    Set<World> getBloodWorlds();
}
```