# Problem 1: Multiples of 3 and 5

> If we list all the natural numbers below 10 that are multiples of 3 or 5, we get 3, 5, 6 and 9. The sum of these multiples is 23.
>
> **Find the sum of all the multiples of 3 or 5 below 1000.**

- **Source**: [projecteuler.net/problem=1](https://projecteuler.net/problem=1)
- **File**: [`Multples.java`](../Multples.java)
- **Category**: Arithmetic

## Approach

The solution uses a straightforward brute-force approach:

1. Iterate through all integers from 1 to 999.
2. For each integer, check if it is divisible by 3 **or** 5 using the modulo operator (`%`).
3. If so, add it to a running total.
4. Print the final sum.

### Key Code

```java
int count = 0;
for (int i = 1; i < 1000; i++) {
    if (i % 3 == 0 || i % 5 == 0) count = count + i;
}
System.out.println(count);
```

## Complexity

- **Time**: O(n) where n = 1000
- **Space**: O(1)

## Alternative Approaches

A mathematical (O(1)) solution exists using the inclusion-exclusion principle and the formula for the sum of an arithmetic series:

```
Sum = SumDivisibleBy(3) + SumDivisibleBy(5) - SumDivisibleBy(15)
```

where `SumDivisibleBy(k) = k * (n/k) * (n/k + 1) / 2` for the largest multiple of `k` below the limit.

---

[Back to Home](Home.md) | [Next: Problem 2 &rarr;](problem-002.md)
