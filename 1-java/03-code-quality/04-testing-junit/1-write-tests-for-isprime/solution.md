Assuming `isPrime` lives in a class called `Primes`:

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

class PrimesTest {
    @Test
    void smallPrimes() {
        assertTrue(Primes.isPrime(2));
        assertTrue(Primes.isPrime(13));
    }

    @Test
    void nonPrimes() {
        assertFalse(Primes.isPrime(1));
        assertFalse(Primes.isPrime(0));
        assertFalse(Primes.isPrime(15));
    }

    @Test
    void negativeNumbersAreNotPrime() {
        assertFalse(Primes.isPrime(-7));
    }
}
```

Each test checks one kind of input, and its name says which. Negative numbers get a test of their own because they are an edge case that is easy to forget.
