Use a third, temporary variable:

```java
int a = 5;
int b = 9;

int temp = a;   // remember a's old value
a = b;
b = temp;

System.out.println(a + " " + b); // 9 5
```
