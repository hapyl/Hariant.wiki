## About

Hariant overhauls a lot of Bukkit systems, so listening to "outdated" events may not be useful or straight up worse.

All existing events **always** have `Hariant` prefixed on them, and it is recommended to listen to a Hariant event instead of Bukkit out, unless it does not exist.

## Examples

Listen for when a player damages a dummy:

```java
@EventHandler
public void handleHariantDamageEvent(HariantDamageEvent ev) {
    // Check if the attacker is a player
    if (!(ev.getAttacker() instanceof HariantPlayer player)) {
        return;
    }
    
    // Check if the entity who got damaged is a dummy entity
    if (!(ev.getEntity() instanceof HariantEntityDummy)) {
        return;
    }
    
    // Send message to the player
    player.sendMessage(Component.text("You hit a dummy!"));
}
```

## Links

1. [Event](https://bukkit.fandom.com/wiki/Event_API_Reference)
