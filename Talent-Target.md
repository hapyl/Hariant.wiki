## About

Some talents may need a target for their execution, and `TalentTarget` gracefully accomplishes it.

Do mind that `TalentTarget` is **not a generic** class, therefore there isn't a static way to prove the required target between `target` and `execute` methods!

## Examples

Example of a talent that requires player to be looking at an entity:

```java
class TalentTargetExample extends Talent {
    
    @Override
    public @NotNull TalentTarget target(@NotNull HariantPlayer player) {
        // Defines that this talent requires player to be looking at an entity
        return TalentTarget.targetEntity(
                // The maximum distance from the player
                20,
                // The lookup radius in a cuboid, 1x1x1 this case, so 2x2x2
                1.0,
                // The block collision of the raycast, ALLOW_PASSABLE in this case, which means
                // the raycast can pass through non-solid blocks (grass, carpets, etc.)
                TalentTargetEntityRayCast.BlockCollision.ALLOW_PASSABLE,
                // The entity priority of the raycast, PLAYER_PRIORITY in this case, which means
                // if raycast hits an entity and a player, the player will be returned, even if the
                // non-player entity was hit first
                TalentTargetEntityRayCast.EntityPriority.PLAYER_PRIORITY,
                // The predicate for the entity collision, `player::canAffect` in this case, which means
                // the player must be able to affect the entity (standard check)
                player::canAffect
        );
    }
    
    @Override
    public @NotNull Response execute(@NotNull HariantPlayer player, @NotNull TalentContext context) {
        // Retrieve the target entity from the `TalentContext`, this can never return `null`, but does
        // throw `ClassCastException` if a wrong type is requested (eg: target expects block, but entity is retrieved)
        final HariantEntity entity = context.retrieve(HariantEntity.class);
        
        // Display the name of the hit entity to the player
        player.sendMessage(Component.text("You are targeting ").append(entity.getName()).append(Component.text("!")));
        return Response.ok();
    }
    
}
```

Example of a talent that requires a custom talent target:

```java
class TalentTargetExample extends Talent {
    
    @Override
    public @NotNull TalentTarget target(@NotNull HariantPlayer player) {
        // Return the custom talent target that requires the player to stand on a specific
        // block, in this example, a GRASS_BLOCK
        return new MyTalentTarget(Material.GRASS_BLOCK);
    }
    
    @Override
    public @NotNull Response execute(@NotNull HariantPlayer player, @NotNull TalentContext context) {
        // Retrieve the block the player is standing on
        final Block blockBelow = context.retrieve(Block.class);
        
        // Send the block the player standing on to the player
        player.sendMessage(Component.text("You are standing on ").append(Component.translatable(blockBelow.translationKey())).append(Component.text("!")));
        return Response.ok();
    }
    
    // Defines the custom talent target
    public static class MyTalentTarget implements TalentTarget {
        
        // The required block
        private final Material requiredBlock;
        
        MyTalentTarget(@NotNull Material requiredBlock) {
            this.requiredBlock = requiredBlock;
        }
        
        @Override
        public @Nullable TalentContext createContext(@NotNull HariantPlayer player) {
            // Get the block below the player
            final Block blockBelow = player.getLocation().getBlock().getRelative(BlockFace.DOWN);
            
            // If it's type is the required block, create `TalentContext` for that block
            if (blockBelow.getType() == requiredBlock) {
                return TalentContext.create(blockBelow);
            }
            
            // Otherwise, return `null` to indicate an error has occurred, which will send the `errorMessage()` 
            // to the player and will NOT execute the talent
            return null;
        }
        
        @Override
        public @NotNull Component errorMessage() {
            // Defines the error message for when talent context is null
            return Component.text("You must be standing on ").append(Component.translatable(requiredBlock.translationKey())).append(Component.text("!"));
        }
    }
    
}
```