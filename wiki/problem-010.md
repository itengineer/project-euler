# Problem 10: Summation of Primes

> The sum of the primes below 10 is 2 + 3 + 5 + 7 = 17.
>
> **Find the sum of all the primes below two million.**

- **Source**: [projecteuler.net/problem=10](https://projecteuler.net/problem=10)
- **File**: [`SumPrimes.java`](../SumPrimes.java)
- **Category**: Prime Numbers

## Approach

The solution iterates through all integers and accumulates the sum of primes:

1. Initialize `sum = 2` (to account for the prime number 2).
2. Starting from `i = 2`, check each number for primality using the `isPrime()` helper.
3. If prime and below 2,000,000, add it to `sum`.
4. If the prime exceeds 2,000,000, stop.

### Primality Test (`isPrime`)

Same trial division approach as Problem 7:

1. Return `false` if `n` is even.
2. Test odd divisors from 3 up to `sqrt(n)`.

### Key Code

```java
long sum = 2;
int i = 2;
while (run) {
    if (isPrime(i)) {
        if (i > 2000000) {
            run = false;
            break;
        }
        sum = sum + i;
    }
    i++;
}
```

## Complexity

- **Time**: O(n * sqrt(n)) where n = 2,000,000
- **Space**: O(1)

## Alternative Approaches

- **Sieve of Eratosthenes**: Create a boolean array of size 2,000,000, mark composites, then sum all indices that remain marked as prime. This runs in O(n log log n) time and O(n) space, which is significantly faster for large limits.

---

[&larr; Problem 9](problem-009.md) | [Back to Home](Home.md)
