```java
static int digitSum(int n) {
    if (n < 10) {
        return n;                       // a single digit is its own sum
    }
    return n % 10 + digitSum(n / 10);
}
```
