# Local variable type inference: var

Since Java 10 you can declare local variables with `var` instead of writing out the type. The compiler infers the type from the value.

```java
var count = 10;                          // int
var name = "Asha";                       // String
var prices = new ArrayList<Double>();    // ArrayList<Double>
var reader = new BufferedReader(new FileReader("data.txt"));
```

## var is not dynamic typing

The variable still has a fixed type; you just didn't write it. This doesn't compile:

```java
var count = 10;
count = "ten";   // error: incompatible types: String cannot be converted to int
```

## Where var works

Only for **local variables** with an initial value: inside methods, and in `for` loops.

```java
for (var item : items) { ... }
for (var i = 0; i < 10; i++) { ... }
```

It doesn't work for fields, method parameters or return types, and it needs a value to infer from:

```java
var x;          // error: cannot infer type
var y = null;   // error: null has no useful type
```

## When to use it

`var` removes noise when the type is obvious from the right-hand side:

```java
// The type is written twice
Map<String, List<Order>> ordersByCustomer = new HashMap<String, List<Order>>();

// Clearer
var ordersByCustomer = new HashMap<String, List<Order>>();
```

Avoid it when the type isn't obvious and matters to the reader:

```java
var result = service.process(data);   // what is result? The reader has to go and look.
```

A good rule: use `var` when a reader can see the type at a glance. While you're learning, writing types explicitly helps you think about them, so this tutorial mostly writes them out.

## Summary

- `var` lets the compiler infer a local variable's type from its initial value.
- The type is still fixed; this isn't dynamic typing.
- Use it when the type is obvious; spell it out when it helps the reader.
