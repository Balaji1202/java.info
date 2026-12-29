# Packages and imports

Large programs have hundreds or thousands of classes. **Packages** organize them into groups, like folders, and prevent name clashes: there can be a `com.shop.order.Item` and a `com.shop.menu.Item`.

## Declaring a package

The first line of a Java file says which package its class belongs to:

```java
package com.example.shop.order;

public class Order {
    ...
}
```

The package must match the folder structure under the source directory:

```
src/main/java/
└── com/example/shop/
    ├── Application.java              package com.example.shop;
    ├── order/
    │   ├── Order.java                package com.example.shop.order;
    │   └── OrderService.java         package com.example.shop.order;
    └── user/
        └── User.java                 package com.example.shop.user;
```

## Naming packages

Package names are all lowercase. By convention they start with a domain name you control, **reversed**, to make them globally unique: a company at `acme.io` uses `io.acme.something`. For personal projects, `com.yourname.project` or `dev.yourname.project` is common.

## Using classes from other packages: import

A class's full name includes its package: `java.util.ArrayList`, `com.example.shop.user.User`. To use a class from another package without writing the full name every time, **import** it:

```java
package com.example.shop.order;

import com.example.shop.user.User;
import java.util.ArrayList;
import java.util.List;

public class Order {
    private final User customer;
    private final List<String> items = new ArrayList<>();
    ...
}
```

Imports go after the `package` line and before the class.

- `import java.util.*;` imports every class in `java.util`. Many style guides prefer explicit imports, and IntelliJ manages them for you anyway (it adds them as you type and removes unused ones with **Optimize Imports**, Ctrl+Alt+O / ⌃⌥O).
- Classes in **`java.lang`** (`String`, `Math`, `Integer`, `System`…) are imported automatically.
- Classes in the **same package** don't need importing.

### Name clashes

If you need two classes with the same simple name, import one and use the full name for the other:

```java
import java.util.Date;

java.sql.Date sqlDate = ...;
Date utilDate = ...;
```

## Packages and access

Remember package-private access from [Access modifiers and encapsulation](info:encapsulation): members with no modifier are visible only within the same package. This lets you keep helper classes and methods internal to a package, with only a few `public` classes as its entry points.

## Organizing a project: by layer or by feature

There are two common approaches.

**By layer**: one package per technical role.

```
com.example.shop.controller
com.example.shop.service
com.example.shop.repository
com.example.shop.model
```

**By feature**: one package per business area, containing all its layers.

```
com.example.shop.order      (OrderController, OrderService, OrderRepository, Order)
com.example.shop.user       (UserController, UserService, UserRepository, User)
```

Packaging by feature usually scales better: related code stays together, and you can make internal classes package-private. Many Spring projects use it.

## Summary

- `package com.example.x;` is the first line of a file and must match its folder.
- Use reversed domain names, all lowercase.
- `import` brings classes from other packages into scope; `java.lang` is automatic.
- Consider organizing larger projects by feature rather than by layer.
