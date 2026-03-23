# Problem 7: 10001st Prime

> By listing the first six prime numbers: 2, 3, 5, 7, 11, and 13, we can see that the 6th prime is 13.
>
> **What is the 10,001st prime number?**

- **Source**: [projecteuler.net/problem=7](https://projecteuler.net/problem=7)
- **File**: [`Prime1001.java`](../Prime1001.java)
- **Category**: Prime Numbers

## Approach

The solution counts primes sequentially using trial division:

1. Start at `i = 2` with a counter at 1.
2. For each `i`, check if it is prime using the `isPrime()` helper.
3. If prime, increment the counter.
4. Stop when the counter reaches 10,002 (offset by 1 due to starting count).

### Primality Test (`isPrime`)

The helper uses trial division optimized for odd numbers:

1. If `n` is even, return `false`.
2. Check odd divisors from 3 up to `sqrt(n)`.
3. If none divide `n`, it is prime.

### Key Code

```java
static boolean isPrime(int n) {
    if (n % 2 == 0) return false;
    for (int i = 3; i * i <= n; i += 2) {
        if (n % i == 0) return false;
    }
    return true;
}
```

## Complexity

- **Time**: O(n * sqrt(n)) where n is the value of the 10,001st prime (~104,729)
- **Space**: O(1)

## Alternative Approaches

- **Sieve of Eratosthenes**: Pre-compute all primes up to an estimated upper bound using the Prime Number Theorem: `p(n) ~ n * ln(n)`. For n = 10,001, the upper bound is approximately 120,000. The sieve runs in O(n log log n) time.

---

[&larr; Problem 6](problem-006.md) | [Back to Home](Home.md) | [Next: Problem 8 &rarr;](problem-008.md)
