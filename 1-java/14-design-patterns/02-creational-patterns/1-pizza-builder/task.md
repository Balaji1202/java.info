importance: 4

---

# A pizza builder

A `Pizza` has a required size, any number of toppings, and an optional "extra cheese" flag. Write a `Pizza` class with a builder so you can write:

```java
Pizza p1 = Pizza.builder("large")
        .topping("mushroom")
        .topping("olive")
        .extraCheese()
        .build();
Pizza p2 = Pizza.builder("small").build();

System.out.println(p1);
System.out.println(p2);
```

and get:

```
large pizza, toppings [mushroom, olive], extra cheese
small pizza, toppings []
```

The finished `Pizza` must be immutable: changing anything after `build()` must not be possible.
