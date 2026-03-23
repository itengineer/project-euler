# Problem 5: Smallest Multiple

> 2520 is the smallest number that can be divided by each of the numbers from 1 to 10 without any remainder.
>
> **What is the smallest positive number that is evenly divisible by all of the numbers from 1 to 20?**

- **Source**: [projecteuler.net/problem=5](https://projecteuler.net/problem=5)
- **File**: [`SmallestMultiple.java`](../SmallestMultiple.java)
- **Category**: LCM / Divisibility

## Approach

The solution uses a brute-force linear scan:

1. Start with `i = 1`.
2. Check if `i` is divisible by every integer from 1 to 20.
3. If yes, print `i` and stop. Otherwise, increment `i` and repeat.

The divisibility check is a single compound boolean expression testing `i % 1 == 0 && i % 2 == 0 && ... && i % 20 == 0`.

### Key Code

```java
boolean run = true;
int i = 1;
while (run) {
    if (i % 1 == 0 && i % 2 == 0 && i % 3 == 0 && ... && i % 20 == 0) {
        System.out.println(i);
        run = false;
    }
    i++;
}
```

## Complexity

- **Time**: O(answer) where answer = 232,792,560
- **Space**: O(1)

## Alternative Approaches

The mathematical approach computes the **Least Common Multiple (LCM)** of 1 through 20 using the identity:

```
LCM(a, b) = a * b / GCD(a, b)
```

applied iteratively:

```
result = LCM(1, 2)
result = LCM(result, 3)
...
result = LCM(result, 20)
```

This runs in O(n log n) time and directly produces the answer: **232,792,560**.

Equivalently, the answer is the product of the highest powers of all primes up to 20:

```
2^4 * 3^2 * 5 * 7 * 11 * 13 * 17 * 19 = 232,792,560
```

---

[&larr; Problem 4](problem-004.md) | [Back to Home](Home.md) | [Next: Problem 6 &rarr;](problem-006.md)
