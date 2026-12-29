```java
static int max(int[] numbers) {
    int best = numbers[0];
    for (int i = 1; i < numbers.length; i++) {
        if (numbers[i] > best) {
            best = numbers[i];
        }
    }
    return best;
}
```
