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
To hook into Blood Night you can get yourself a BloodNightAPI instance.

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

# Events
Blood night provides some events.

## BloodNightBeginEvent
This event is called when a blood night has been started.\
This event is cancelable. A blood night will not be started if the event has been canceled.

```java
/**
 * Event which is fired when a blood nights begins.
 */
@Getter
public class BloodNightBeginEvent extends WorldEvent implements Cancellable {

    private static final HandlerList HANDLERS = new HandlerList();
    private boolean cancel;

    /**
     * Create a new Blood Night Begin Event.
     *
     * @param world world where the blood night has begun.
     */
    public BloodNightBeginEvent(World world) {
        super(world);
    }

    public static HandlerList getHandlerList() {
        return HANDLERS;
    }

    @Override
    public @NotNull HandlerList getHandlers() {
        return HANDLERS;
    }

    @Override
    public boolean isCancelled() {
        return cancel;
    }

    @Override
    public void setCancelled(boolean cancel) {
        this.cancel = cancel;
    }
}
```

## BloodNightEndEvent
This event is called when a blood night has ended.

```
/**
 * Event which is fired when a blood nights ends.
 */
@Getter
public class BloodNightEndEvent extends WorldEvent {

    private static final HandlerList HANDLERS = new HandlerList();

    /**
     * Create a new Blood Night End Event.
     *
     * @param world world where the blood night has ended.
     */
    public BloodNightEndEvent(World world) {
        super(world);
    }

    public static HandlerList getHandlerList() {
        return HANDLERS;
    }

    @Override
    public @NotNull HandlerList getHandlers() {
        return HANDLERS;
    }
}
```