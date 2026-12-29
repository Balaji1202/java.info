Do a normal binary search, but when you find the target, remember the position and keep searching the left half:

```java
public class Main {
    static int firstIndexOf(int[] sorted, int target) {
        int low = 0;
        int high = sorted.length - 1;
        int found = -1;
        while (low <= high) {
            int mid = (low + high) >>> 1;
            if (sorted[mid] == target) {
                found = mid;          // remember it...
                high = mid - 1;       // ...but keep looking to the left
            } else if (sorted[mid] < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }
        return found;
    }

    public static void main(String[] args) {
        int[] prices = {5, 10, 10, 10, 10, 25, 40};
        System.out.println(firstIndexOf(prices, 10));   // 1
        System.out.println(firstIndexOf(prices, 40));   // 6
        System.out.println(firstIndexOf(prices, 7));    // -1
    }
}
```

Output:

```
1
6
-1
```

Each step still halves the range, so it's O(log n). When the loop ends, `found` holds the leftmost match, because after every match we only looked further left.

Walking left from any match would be O(n) in the worst case: think of an array where all million items are 10.
