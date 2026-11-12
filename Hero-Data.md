## About

Hero data is used to store hero-related per-player data, with automatic management creation/disposal upon player death.

Hero data is designed to exist as long as player exists, if player has died in the game, all hero data that belongs to them is cleared, and `dispose()` method is called to remove all the necessary objects, like summoned entities, etc.

## Tickings

Hero data has a built-in `tick()` method is called each tick the data exists for the player.

## Important

**Each hero must have exactly one hero data associated with them.**

## Examples

```java
// Defines the hero data class for `Archer`
class MyHeroData extends HeroData<HeroArcher> {
    // Some variable that keeps the count
    public int someCount;
    
    // Some variable that tracks whether something has been done
    public boolean hasDoneSomethingAtLeastOnce;
    
    // Some variable that stores an entity that player summons
    private final Entity someEntity;
    
    public MyHeroData(@NotNull HeroArcher hero, @NotNull HariantPlayer player) {
        super(hero, player);
        
        // Create some entity, this is just an example, usually is done with a separate method
        this.someEntity = createEntity();
    }
    
    @Override
    public void dispose() {
        // Dispose of the summoned entity
        this.someEntity.remove();
    }

    @Override
    public void tick() {
        // Teleport the entity above the player each tick
        this.someEntity.teleport(player.getLocation().add(0, 2, 0));
    }
}

public void playerDoesSomething(@NotNull HariantPlayer player) {
    // Retrieve the hero data for the given hero. This method will never return `null`, and will
    // create the data with the given constructor if it does not already exist for the player
    final MyHeroData heroData = player.getHeroData(HeroRegistry.ARCHER, MyHeroData::new);
    
    heroData.someCount++;
    heroData.hasDoneSomethingAtLeastOnce = true;
}
```