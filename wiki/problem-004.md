# Problem 4: Largest Palindrome Product

> A palindromic number reads the same both ways. The largest palindrome made from the product of two 2-digit numbers is 9009 = 91 x 99.
>
> **Find the largest palindrome made from the product of two 3-digit numbers.**

- **Source**: [projecteuler.net/problem=4](https://projecteuler.net/problem=4)
- **File**: [`Palindrome.java`](../Palindrome.java)
- **Category**: Number Theory

## Approach

The solution uses brute-force search with palindrome validation:

1. Iterate over all pairs `(i, j)` where `1 <= i, j < 999`.
2. Compute the product `i * j`.
3. Check if the product is a palindrome using the `isPalin()` helper method.
4. Track the maximum palindromic product found.

### Palindrome Check (`isPalin`)

The helper converts the number to a string, extracts individual digits into an array, and checks symmetry:

- For 4-digit numbers: checks `s[0] == s[3]` and `s[1] == s[2]`.
- For 6-digit numbers: checks `s[0] == s[5]`, `s[1] == s[4]`, and `s[2] == s[3]`.
- Other lengths return `false` (products of two 3-digit numbers are 4-6 digits).

### Key Code

```java
static boolean isPalin(int number) {
    String temp = Integer.toString(number);
    int[] s = new int[temp.length()];
    for (int i = 0; i < temp.length(); i++) {
        s[i] = temp.charAt(i) - '0';
    }
    if (temp.length() == 4) {
        if (s[0] == s[3] && s[1] == s[2]) return true;
    }
    if (temp.length() == 6) {
        if (s[0] == s[5] && s[1] == s[4] && s[2] == s[3]) return true;
    }
    return false;
}
```

## Complexity

- **Time**: O(n^2) where n = 999 (about 998,001 iterations)
- **Space**: O(d) where d is the number of digits in the product

## Alternative Approaches

A more efficient approach would iterate downward from 999 and use early termination once a palindrome is found that cannot be exceeded.

---

[&larr; Problem 3](problem-003.md) | [Back to Home](Home.md) | [Next: Problem 5 &rarr;](problem-005.md)
