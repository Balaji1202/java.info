```java
static boolean isPrime(int n) {
    if (n < 2) {
        return false;
    }
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) {
            return false;
        }
    }
    return true;
}
```

Checking up to the square root is enough: if `n` had a factor larger than its square root, it would also have one smaller.
