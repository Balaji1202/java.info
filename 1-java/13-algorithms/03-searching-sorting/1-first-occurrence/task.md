importance: 3

---

# Find the first occurrence

`Arrays.binarySearch` finds *a* position of the value, but if the value appears several times, it doesn't say which one:

```java
int[] prices = {5, 10, 10, 10, 10, 25, 40};
System.out.println(Arrays.binarySearch(prices, 10));   // 3, but it could be any of 1..4
```

Write `static int firstIndexOf(int[] sorted, int target)` that returns the **first** index of `target` in a sorted array, or `-1` if it's not there. It must stay O(log n): don't find any match and then walk left one step at a time.
