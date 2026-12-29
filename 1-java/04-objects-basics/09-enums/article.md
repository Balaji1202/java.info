# Enums

Some values come from a small, fixed set: the days of the week, the status of an order, the sizes of a coffee. You could use strings like `"PENDING"`, but then nothing stops a typo like `"PENDNG"`. An **enum** (short for enumeration) defines a type with a fixed list of possible values.

## Declaring an enum

```java
public enum OrderStatus {
    PENDING,
    PAID,
    SHIPPED,
    DELIVERED,
    CANCELLED
}
```

Using it:

```java
OrderStatus status = OrderStatus.PENDING;

if (status == OrderStatus.PENDING) {
    System.out.println("Waiting for payment");
}

status = OrderStatus.PENDNG;   // compile error: the typo is caught immediately
```

Each enum value exists exactly once, so comparing with `==` is correct and safe for enums.

## Enums and switch

Enums work beautifully with switch expressions. And if you handle every value, you don't need a `default`:

```java
String message = switch (status) {
    case PENDING -> "Waiting for payment";
    case PAID -> "Preparing your order";
    case SHIPPED -> "On its way";
    case DELIVERED -> "Delivered";
    case CANCELLED -> "Cancelled";
};
```

If someone later adds `RETURNED` to the enum, this switch stops compiling until it's handled. That's exactly the kind of help you want.

## Built-in methods

```java
OrderStatus s = OrderStatus.SHIPPED;

s.name()                          // "SHIPPED"
s.ordinal()                       // 2 (position, starting at 0)
OrderStatus.valueOf("PAID")       // OrderStatus.PAID
OrderStatus.values()              // array of all values, in order

for (OrderStatus st : OrderStatus.values()) {
    System.out.println(st);
}
```

`valueOf` throws an `IllegalArgumentException` if the text doesn't match any value exactly.

```warn
Don't store `ordinal()` in a database or file. If someone reorders or inserts a value in the enum, every stored number silently changes meaning. Store `name()` instead.
```

## Enums with fields and methods

Enums are full classes. Each value can carry data, set through a constructor:

```java
public enum CoffeeSize {
    SMALL(250, 120),
    MEDIUM(350, 150),
    LARGE(450, 180);

    private final int millilitres;
    private final int priceInRupees;

    CoffeeSize(int millilitres, int priceInRupees) {
        this.millilitres = millilitres;
        this.priceInRupees = priceInRupees;
    }

    public int millilitres() { return millilitres; }
    public int price() { return priceInRupees; }

    public boolean isLarge() {
        return this == LARGE;
    }
}

System.out.println(CoffeeSize.MEDIUM.price());   // 150
```

The values list comes first, ending with a `;`. Enum constructors are always private: no one can create new values.

You can also attach behavior that depends on the value, which keeps logic next to the data it belongs to:

```java
public enum OrderStatus {
    PENDING, PAID, SHIPPED, DELIVERED, CANCELLED;

    public boolean canCancel() {
        return this == PENDING || this == PAID;
    }
}

if (order.status().canCancel()) { ... }
```

## EnumSet and EnumMap

For sets and maps whose keys are enum values, Java has special, very fast collections:

```java
Set<DayOfWeek> weekend = EnumSet.of(DayOfWeek.SATURDAY, DayOfWeek.SUNDAY);
Map<OrderStatus, Integer> counts = new EnumMap<>(OrderStatus.class);
```

You'll learn about sets and maps in the [Collections](info:collections-intro) section.

## Summary

- An enum is a type with a fixed set of named values: `enum Status { A, B, C }`.
- Compare enum values with `==`; switch over them without a `default` when all values are covered.
- `name()`, `valueOf()` and `values()` convert between enums and text.
- Enums can have fields, constructors and methods.
