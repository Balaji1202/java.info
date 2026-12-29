```java
public class Main {
    public static void main(String[] args) {
        TrafficLight light = TrafficLight.RED;
        for (int i = 0; i < 4; i++) {
            System.out.println(light + " for " + light.seconds() + "s");
            light = light.next();
        }
    }
}

enum TrafficLight {
    RED(30),
    GREEN(25),
    YELLOW(5);

    private final int seconds;

    TrafficLight(int seconds) {
        this.seconds = seconds;
    }

    public int seconds() {
        return seconds;
    }

    public TrafficLight next() {
        return switch (this) {
            case RED -> GREEN;
            case GREEN -> YELLOW;
            case YELLOW -> RED;
        };
    }
}
```

The seconds are passed to the enum's constructor and stored in a `final` field, so each value carries its own duration.

`next()` uses a switch expression over `this`. It covers all three values, so it needs no `default`. If someone later adds a `FLASHING` light, this switch stops compiling until they decide what comes after it.
