```java
static boolean isPalindrome(String s) {
    String lower = s.toLowerCase();
    int left = 0, right = lower.length() - 1;
    while (left < right) {
        if (lower.charAt(left) != lower.charAt(right)) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

A shorter version uses `StringBuilder`: `new StringBuilder(lower).reverse().toString().equals(lower)`.
