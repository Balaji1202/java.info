# The Object class

Every class in Java, directly or indirectly, extends `java.lang.Object`. If you don't write `extends`, the compiler adds `extends Object`. So every object, of any class, has the methods that `Object` defines.

## The methods you'll care about

| Method | Default behavior | Override it? |
|---|---|---|
| `toString()` | class name + `@` + a hash, like `Account@1b6d3586` | often: for readable output |
| `equals(Object o)` | same as `==` (same object) | for value-like classes |
| `hashCode()` | a number based on object identity | always together with `equals` |
| `getClass()` | the object's runtime class | can't (it's final) |

There are a few more (`wait`, `notify`, `clone`, `finalize`) that you'll rarely or never use in modern code.

## toString

```java
@Override
public String toString() {
    return "Product[name=" + name + ", price=" + price + "]";
}
```

It's called automatically by `println`, string concatenation, the debugger and logging libraries. See [Method overriding and super](info:overriding).

## equals and hashCode

Covered in detail in [equals and hashCode](info:equals-hashcode). The key rule: override both or neither, using the same fields.

## getClass

```java
Object o = "hello";
o.getClass()                 // class java.lang.String
o.getClass().getSimpleName() // "String"
```

It's mostly used in logging and in [reflection](info:reflection).

## Object as a type

Since everything is an `Object`, a variable of type `Object` can hold anything:

```java
Object a = "text";
Object b = 42;           // autoboxed Integer
Object c = new int[3];
```

But you can only call `Object`'s methods on it. To do more, you'd have to check and convert the type. Before generics existed, collections held plain `Object`s and code was full of such conversions. Today, you should rarely need `Object` as a type; generics give you type-safe alternatives.

## Records, enums and Object

Records override `toString`, `equals` and `hashCode` for you, based on their components. Enums have a `toString` that returns the constant's name, and they compare by identity, which is correct because each constant exists once.

## Summary

- Every class extends `Object`, so every object has `toString`, `equals`, `hashCode` and `getClass`.
- Override `toString` for readable output, and `equals` with `hashCode` for value equality.
- Records do these overrides for you.
