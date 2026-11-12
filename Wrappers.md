## About

Hariant runs on top of Paper, therefore, most of the plugin functionality is a wrapper, as example `HariantEntity -> Entity`, etc.

## Conversions 

For most operations, the API takes and passes the wrapper types already, but in case when conversion is needed, `Hariant` helper class can be used.

## Handles

The wrapped objects are called "handles"; although getting a handle is
rarely needed, since Hariant "mimics" the Bukkit methods, it can be retrieved by using `getHandle()` method.

## Examples

Get the HariantPlayer for a Bukkit player inside of an event:

```java
@EventHandler
public void handlePlayerMoveEvent(PlayerMoveEvent ev) {
    // Get the player optional, or else `null` if they don't exist
    final HariantPlayer player = Hariant.getPlayer(ev.getPlayer()).orElse(null);
    
    // If `player` is null, it means they are not inside a game
    if (player == null) {
        return;
    }
    
    // Send the message to the player
    player.sendMessage(Component.text("You moved!"));
}
```

Get the handle of an entity to get their hurt sound:

```java
public void someMethod(@NotNull HariantEntity entity) {
    // Get the handle of the hariant entity, can never be `null`
    final LivingEntity bukkitEntity = entity.getHandle();
    
    // Get the sound the entity makes when they take damage
    final Sound hurtSound = bukkitEntity.getHurtSound();
    
    // `LivingEntity#getHurtSound` may return `null`
    if (hurtSound == null) {
        return;
    }
    
    // Play the sound with the pitch value of `2.0f`
    entity.playSound(hurtSound, 2.0f);
}
```

## Links

1. [Optional](https://www.w3schools.com/java/java_optional.asp)
2. [Event](https://bukkit.fandom.com/wiki/Event_API_Reference)
