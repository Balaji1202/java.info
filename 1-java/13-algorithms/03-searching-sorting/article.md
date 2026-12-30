deep: true

---

# Searching and sorting

This is a deep dive: it builds on [Algorithmic complexity](info:complexity) and [recursion](info:recursion) to implement classic algorithms that the standard library already provides. You can skip it and continue with [Design principles: SOLID](info:solid).

Java's libraries already sort and search very well, and in real code you should use them. But a couple of classic algorithms are worth understanding: they show how good algorithms get their speed, they come up in interviews, and the ideas reappear everywhere.

## Linear search

Check each item until you find it:

```java
static int indexOf(int[] items, int target) {
    for (int i = 0; i < items.length; i++) {
        if (items[i] == target) {
            return i;
        }
    }
    return -1;
}
```

O(n). It's what `list.contains` and `list.indexOf` do. It works on any list, sorted or not.

## Binary search

If the items are **sorted**, you can do much better. Look at the middle item. If it's the target, done. If the target is smaller, it must be in the left half; otherwise the right half. Repeat on that half.

```java
static int binarySearch(int[] sorted, int target) {
    int low = 0;
    int high = sorted.length - 1;
    while (low <= high) {
        int mid = (low + high) >>> 1;     // middle, without overflow
        if (sorted[mid] == target) {
            return mid;
        } else if (sorted[mid] < target) {
            low = mid + 1;                // search the right half
        } else {
            high = mid - 1;               // search the left half
        }
    }
    return -1;
}
```

Each step halves the remaining range, so a million items need at most 20 steps: **O(log n)**. It's like finding a word in a paper dictionary.

In real code: `Arrays.binarySearch(array, key)` and `Collections.binarySearch(list, key)`. Both require sorted input; on unsorted data, they return wrong answers without any error.

## Sorting

### A simple sort: insertion sort

Insertion sort works like sorting cards in your hand: take each item and slide it left until it's in place.

```java
static void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int current = a[i];
        int j = i - 1;
        while (j >= 0 && a[j] > current) {
            a[j + 1] = a[j];   // shift bigger items right
            j--;
        }
        a[j + 1] = current;
    }
}
```

It's O(n²) in general, but very fast for small or nearly sorted arrays. Real sort implementations use it for small chunks.

### A fast sort: merge sort

Merge sort uses **divide and conquer**: split the array in half, sort each half (recursively), then **merge** the two sorted halves.

```java
static int[] mergeSort(int[] a) {
    if (a.length <= 1) {
        return a;                                   // base case
    }
    int mid = a.length / 2;
    int[] left = mergeSort(Arrays.copyOfRange(a, 0, mid));
    int[] right = mergeSort(Arrays.copyOfRange(a, mid, a.length));
    return merge(left, right);
}

static int[] merge(int[] left, int[] right) {
    int[] result = new int[left.length + right.length];
    int i = 0, j = 0, k = 0;
    while (i < left.length && j < right.length) {
        result[k++] = left[i] <= right[j] ? left[i++] : right[j++];
    }
    while (i < left.length) result[k++] = left[i++];
    while (j < right.length) result[k++] = right[j++];
    return result;
}
```

There are log n levels of splitting, and each level does O(n) work merging, so merge sort is **O(n log n)**, always. Using `<=` when merging keeps equal items in their original order, making the sort **stable**.

### What Java uses

- **Objects** (`Collections.sort`, `List.sort`, `Arrays.sort` on objects) use **TimSort**, a merge sort variant that detects already sorted runs. It's stable and O(n log n). Stability matters when you sort by one field and then another; see [Sorting: Comparable and Comparator](info:sorting).
- **Primitives** (`Arrays.sort(int[])`) use a dual-pivot **quicksort**, very fast on average, with fallbacks that keep even the worst case at O(n log n). Stability doesn't matter for plain numbers.

O(n log n) is the best possible for sorting by comparing items, so you won't beat the built-in sorts by writing your own.

## Summary

- Linear search is O(n) and works on anything; binary search is O(log n) but needs sorted data.
- Insertion sort is O(n²) but good for small inputs; merge sort is O(n log n) by divide and conquer.
- Java sorts objects with stable TimSort and primitives with quicksort. Use them rather than your own.
