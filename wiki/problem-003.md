# Problem 3: Largest Prime Factor

> The prime factors of 13195 are 5, 7, 13 and 29.
>
> **What is the largest prime factor of the number 600851475143?**

- **Source**: [projecteuler.net/problem=3](https://projecteuler.net/problem=3)
- **File**: [`Prime.java`](../Prime.java)
- **Category**: Prime Numbers

## Approach

The solution uses **trial division** to find all prime factors:

1. Start with divisor `d = 2` and `n = 600851475143`.
2. While `n > 1`:
   - While `d` divides `n`, print `d` and divide `n` by `d`.
   - Increment `d`.
3. The last printed factor is the largest prime factor.

This works because factors are discovered in ascending order. Composite divisors are never reached because their prime components have already been divided out.

### Key Code

```java
int d = 2;
long n = 600851475143L;
while (n > 1) {
    while (n % d == 0) {
        System.out.println(d);
        n = n / d;
    }
    d = d + 1;
}
```

## Complexity

- **Time**: O(sqrt(n)) in the worst case (when `n` is prime)
- **Space**: O(1)

## Notes

- The `long` type is used for `n` because 600851475143 exceeds the range of `int` (max ~2.1 billion).
- The algorithm naturally terminates early once all small factors are divided out; the remaining value of `n` is the largest prime factor.

---

[&larr; Problem 2](problem-002.md) | [Back to Home](Home.md) | [Next: Problem 4 &rarr;](problem-004.md)
