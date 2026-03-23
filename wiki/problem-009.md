# Problem 9: Special Pythagorean Triplet

> A Pythagorean triplet is a set of three natural numbers, a < b < c, for which,
>
> a^2 + b^2 = c^2
>
> For example, 3^2 + 4^2 = 9 + 16 = 25 = 5^2.
>
> There exists exactly one Pythagorean triplet for which a + b + c = 1000.
>
> **Find the product abc.**

- **Source**: [projecteuler.net/problem=9](https://projecteuler.net/problem=9)
- **File**: [`Pythagorean.java`](../Pythagorean.java)
- **Category**: Number Theory

## Approach

The solution uses a double nested loop to search for the triplet:

1. Iterate `a` from 1 to 499 and `b` from 1 to 499.
2. Compute `c = sqrt(a^2 + b^2)`.
3. Verify that `c` is an integer by checking `round(c)^2 == a^2 + b^2`.
4. Check if `a + b + c == 1000`.
5. If both conditions are met, print the triplet and break.

### Key Code

```java
for (int i = 1; i < 500; i++) {
    for (int j = 1; j < 500; j++) {
        a2 = i * i;
        b2 = j * j;
        double temp = Math.sqrt((double)(a2 + b2));
        long l = Math.round(temp);
        if (l * l == (a2 + b2)) {
            c = (int) l;
            if ((a + b + c) == 1000) {
                System.out.println("a=" + a + " b=" + b + " c=" + c);
                break;
            }
        }
    }
}
```

## Complexity

- **Time**: O(n^2) where n = 500
- **Space**: O(1)

## Alternative Approaches

Since `a + b + c = 1000`, we can substitute `c = 1000 - a - b` and solve:

```
a^2 + b^2 = (1000 - a - b)^2
```

Expanding and simplifying:

```
b = (500000 - 1000a) / (1000 - a)
```

This reduces the search to a single loop over `a`, checking if `b` is a positive integer.

---

[&larr; Problem 8](problem-008.md) | [Back to Home](Home.md) | [Next: Problem 10 &rarr;](problem-010.md)
