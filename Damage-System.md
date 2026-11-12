## About

Hariant completely overhauls the vanilla damage system, therefore, there are special ways of dealing damage.

## Damage Source

`DamageSource` is the source from which the damage comes from, which includes the `DamageSourceIdentity` identified of the damage, the base damage, element type, damage components, etc.

## Damage Components

All damage sources have components, which are used for damage calculations in the exact order specified.

Most of the time, `DamageComponents.ofCommon()` is used, which includes Defense, Elemental Resistance, Elemental DMG Bonus, Critical components, but you can always specify the order you need, or use a different built-in list of components.

## Class VS Builder

There are two main ways of creating the damage source, using a class and using a builder.

Class requires more boilerplate, but has an advantage of `instanceof` checks when needed, class constructions are also immutable.

Builder on the other hand allows mutating the damage source before passing in to the damage method. 

**It is highly recommended to use the class approach!**

## Examples

```java
class DamageExamples {
    
    // Create a fields for damage source identity
    private final DamageSourceIdentity damageSourceIdentity = DamageSourceIdentity.create(
            // The unique key of the damage source
            Key.ofString("damage_source_unique_key"),
            // The user-friendly name of the damage source
            Component.text("My Damage Source"),
            // The death message that will be displayed if player dies by this damage source
            DeathMessage.create("{player} was killed by my damage source [by {killer}]")
    );
    
    // Use `AttributeScaling` for dynamic damage scaling based on the source's ATK, add @DisplayField annotation
    // if used inside a talent to automatically put the damage to the attribute description
    private final @DisplayField AttributeScaling damage = AttributeScaling.create(AttributeType.ATTACK, 50);
    
    void damageExamples(@NotNull HariantEntity source, @NotNull HariantEntity entity) {
        // Create `MyDamageSource` with the damage based on source's ATK
        final MyDamageSource myDamageSource = new MyDamageSource(source, damage.getScaledValue(source));
        
        // Deal the damage to the entity
        entity.damage(myDamageSource);
        
        // Same as above, but using a builder
        entity.damage(
                // Note that we don't set damage components, damage flags or element units, that's because
                // builder defaults those value to `DamageComponents.ofCommon()`, `Set.of()` and `0` respectively
                DamageSource.builder(damageSourceIdentity, damage.getScaledValue(source))
                            .damageType(DamageType.TALENT)
                            .elementType(ElementType.ICE)
                            .build()
        );
    }
    
    // Define a custom damage source class that extends `DamageSourceImpl`
    public class MyDamageSource extends DamageSourceImpl {
        
        MyDamageSource(@NotNull HariantEntity source, double damage) {
            super(
                    // Use the damage source identity from above
                    damageSourceIdentity,
                    // Use the damage source
                    source,
                    // Set the damage type to be TALENT
                    DamageType.TALENT,
                    // Set the element to be ICE
                    ElementType.ICE,
                    // Use default damage components
                    DamageComponents.ofCommon(),
                    // Use empty damage flags
                    Set.of(),
                    // Use the passed damage
                    damage,
                    // This damage does not apply elements, so set to `0`
                    0
            );
        }
        
    }
    
}
```