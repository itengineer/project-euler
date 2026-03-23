# Problem 6: Sum Square Difference

> The sum of the squares of the first ten natural numbers is,
>
> 1^2 + 2^2 + ... + 10^2 = 385
>
> The square of the sum of the first ten natural numbers is,
>
> (1 + 2 + ... + 10)^2 = 55^2 = 3025
>
> Hence the difference between the sum of the squares of the first ten natural numbers and the square of the sum is 3025 - 385 = 2640.
>
> **Find the difference between the sum of the squares of the first one hundred natural numbers and the square of the sum.**

- **Source**: [projecteuler.net/problem=6](https://projecteuler.net/problem=6)
- **File**: [`SumSquareDifference.java`](../SumSquareDifference.java)
- **Category**: Arithmetic

## Approach

The solution computes both values in a single pass:

1. Iterate from 1 to 100.
2. Accumulate `sum1` = sum of squares (i * i).
3. Accumulate `sum2` = sum of values (i).
4. After the loop, square `sum2`.
5. Print `sum2 - sum1`.

### Key Code

```java
long sum1 = 0;
long sum2 = 0;
for (int i = 1; i < 101; i++) {
    sum1 = sum1 + i * i;
    sum2 = sum2 + i;
}
sum2 = sum2 * sum2;
System.out.println(sum2 - sum1);
```

## Complexity

- **Time**: O(n) where n = 100
- **Space**: O(1)

## Alternative Approaches

Closed-form formulas exist for both components:

- Sum of first n numbers: `n * (n + 1) / 2`
- Sum of squares of first n numbers: `n * (n + 1) * (2n + 1) / 6`

Using these, the answer can be computed in O(1) time:

```
difference = [n(n+1)/2]^2 - n(n+1)(2n+1)/6
```

---

[&larr; Problem 5](problem-005.md) | [Back to Home](Home.md) | [Next: Problem 7 &rarr;](problem-007.md)
