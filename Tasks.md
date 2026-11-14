## About

HariantTask is designed to simplify delayed/repeated operations, and should only be used for the gameplay.

For non-gameplay related tasks, use the `BukkitTask`.

## Types of Tasks

There are different types of built-in tasks:

1. `HariantTask`
   1. The base task class.
2. `HariantTickingTask`
   1. A task implementation with built-in `tick` variable that is incremented after each iteration.

## Scheduler

The task starter, defines how a task should behave.

1. `Scheduler.ofNow()` - schedules the task to run at the next server tick.
2. `Scheduler.ofTimer(5, 1)` - schedules the task to repeatably run, until `cancel()` is manually called.
   1. Takes two arguments:
      1. `delay` - the number of ticks to wait before starting the task
      2. `period` - the number of ticks to wait before each run
   2. Has two overloads:
      1. `Scheduler.ofTimer(1)` - defaults the `delay` to `0`
      2. `Scheduler.ofTimer()` - default the `delay` to `0` and `period` to `1`
3. `Scheduler.ofDelayed(30)` - schedules the task to run after the given number of ticks.

## Delegates

Most of the abilities are just glorified tasks under the hood, and some of them should not keep running when entity/player dies.

For this case, delegates exist, allowing to delegate any `Cancellable` to the entity, which will cancel it when entity dies.

There are two types of delegates:

1. `INTERRUPTABLE` - can be interrupted by a talent with interruption (eg: Arcane Mute)
2. `PERSISTENT` - can only be interrupted by entity death.

## Examples

```java
void taskExamples(@NotNull HariantPlayer player) {
    // Schedules a delayed task that runes after `40` ticks and sends a message to the player
    new HariantTask(Scheduler.ofDelayed(40)) {
        @Override
        public void run() {
            player.sendMessage(Component.text("This message is sent with 2s delay!"));
        }
    };
    
    // Schedules a repeating task that runes until the condition is met, with `5` ticks of delay before starting the task
    new HariantTickingTask(Scheduler.ofTimer(5, 1)) {
        @Override
        public void run(int tick) {
            // If current tick is `10`, cancel the task and do not send the message
            if (tick >= 10) {
                this.cancel();
                return;
            }
            
            player.sendMessage(Component.text("This task is called %s/10 times!".formatted(tick)));
        }
    };
    
    // Delegate this task to the player, so it is cancelled when the player dies
    player.delegate(
            new HariantTask(Scheduler.ofTimer()) {
                @Override
                public void run() {
                    // Send the message to the player each tick they're alive
                    player.sendMessage(Component.text("The task is ticking!"));
                }
                
                // Override `onCancel` method, which is called when task is cancelled, which will happen when player dies in this examples
                @Override
                public void onCancel() {
                    // Send the message the the task was cancelled
                    player.sendMessage(Component.text("The task was cancelled because you died!"));
                }
                
            },
            // The delegate type is PERSISTENT, meaning only death can interrupt it (or manual `cancel()`)
            DelegateType.PERSISTENT
    );
}
```
