```java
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
