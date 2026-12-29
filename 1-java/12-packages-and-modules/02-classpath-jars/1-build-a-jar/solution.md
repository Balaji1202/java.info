```bash
javac -d out $(find src -name "*.java")                                   # 1
java -cp out com.shop.billing.Invoice                                     # 2
jar --create --file shop.jar --main-class com.shop.billing.Invoice -C out .   # 3
java -jar shop.jar                                                        # 4
```

- `-d out` writes `out/com/shop/user/Customer.class` and `out/com/shop/billing/Invoice.class`, in folders that match the packages.
- To run, give the classpath (`-cp out`) and the class's **full** name, `com.shop.billing.Invoice`. `java -cp out Invoice` would fail, because there's no class called just `Invoice`.
- `--main-class` writes the main class into the JAR's manifest, which is what lets `java -jar` start it without naming a class.
- `-C out .` means "change to `out`, then add everything", so the paths inside the JAR start at `com/`, not `out/com/`.

On Windows, `$(find ...)` doesn't work in `cmd`; list the files yourself, or let an IDE or build tool compile them.
