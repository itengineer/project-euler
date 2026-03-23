# Problem 8: Largest Product in a Series

> The four adjacent digits in the 1000-digit number that have the greatest product are 9 x 9 x 8 x 9 = 5832.
>
> **Find the thirteen adjacent digits in the 1000-digit number that have the greatest product. What is the value of this product?**

- **Source**: [projecteuler.net/problem=8](https://projecteuler.net/problem=8)
- **File**: [`LargestProduct.java`](../LargestProduct.java)
- **Category**: Strings / Arrays

## Approach

The solution uses a sliding window over the digit string:

1. Store the 1000-digit number as a `String`.
2. Convert each character to its integer digit value and store in an `int[]` array.
3. Slide a window of size 13 across the array.
4. For each window position, compute the product of all 13 digits.
5. Track the maximum product found.

### Key Code

```java
int[] s = new int[temp.length()];
for (int i = 0; i < temp.length(); i++) {
    s[i] = temp.charAt(i) - '0';
}

long max = 0;
for (int i = 0; i < temp.length() - 13; i++) {
    long product = s[i] * s[i+1] * s[i+2] * s[i+3] * s[i+4] *
                   s[i+5] * s[i+6] * s[i+7] * s[i+8] * s[i+9] *
                   s[i+10] * s[i+11] * s[i+12];
    if (product > max) max = product;
}
```

## Complexity

- **Time**: O(n * k) where n = 1000 digits and k = 13 (window size)
- **Space**: O(n) for the digit array

## Notes

- The product is stored as `long` because the maximum possible product of 13 digits (9^13 = ~2.5 trillion) exceeds the `int` range.
- A zero digit in the window resets the product to 0, which is handled naturally.

## Alternative Approaches

A true sliding window can maintain a running product by dividing out the leftmost digit and multiplying in the new rightmost digit, but this requires special handling of zeros and may not improve performance significantly for k = 13.

---

[&larr; Problem 7](problem-007.md) | [Back to Home](Home.md) | [Next: Problem 9 &rarr;](problem-009.md)
