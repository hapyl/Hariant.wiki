## About

Decimal is a custom `Number` type that is used for storing different kind of numbers with a built-in formatter that can be used as a `Component`.

Internally, Decimal stores a single value and provides the conversion methods as declared by `Number` (`intValue`, `doubleValue`, etc.).

## DisplayField

`@DisplayField` is an annotation that can be applied to any field whose type implements `ComponentFormatter` inside a supported class (eg: Talent).

It automatically converts those fields into attribute description for said classes. 

## Examples

```java
class DecimalExamples {
    
    // Stores the value of `8`, will be displayed as "Number Of Things 8"
    private final @DisplayField Decimal numberOfThings = Decimal.ofValue(8);
    
    // Stores the value of `70` (3.5 * 20 = 70), will be displayed as "Duration Of Something 3.5s"
    private final @DisplayField Decimal durationOfSomething = Decimal.ofSeconds(3.5f);
    
    // Stores the value of `45`, will be displayed as "My Angle 45°"
    private final @DisplayField(name = "My Angle") Decimal angleOfProjectile = Decimal.ofAngle(45);
    
    public void decimalExamples() {
        // Do something `8` times
        doSomething(numberOfThings.intValue());
        
        // Calling `intValue` in Decimal that is storing seconds return the tick value
        final int durationInTicks = durationOfSomething.intValue();
        
        // Gets the angle value and convert to radians for something to use
        final double angleInRadians = Math.toRadians(angleOfProjectile.doubleValue());
    }
}
```

## Warnings

Fields annotated with `@DisplayField` **must not** be `static`, since it is not supported.