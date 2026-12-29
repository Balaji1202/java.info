importance: 5

---

# Traffic light

Create an enum `TrafficLight` with the values `RED`, `GREEN` and `YELLOW`.

- Each value knows how many seconds it stays on: red 30, green 25, yellow 5. Provide a method `seconds()`.
- A method `next()` returns the light that comes after it: red → green → yellow → red.

```java
TrafficLight light = TrafficLight.RED;
for (int i = 0; i < 4; i++) {
    System.out.println(light + " for " + light.seconds() + "s");
    light = light.next();
}
```

should print:

```
RED for 30s
GREEN for 25s
YELLOW for 5s
RED for 30s
```
