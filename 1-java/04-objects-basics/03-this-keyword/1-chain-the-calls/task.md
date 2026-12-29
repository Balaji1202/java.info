importance: 4

---

# Chain the calls

Write a class `Order` so that this code works:

```java
new Order("Asha")
        .add("pen", 2)
        .add("notebook", 1)
        .add("eraser", 3)
        .print();
```

and prints:

```
Order for Asha:
  2 x pen
  1 x notebook
  3 x eraser
```
