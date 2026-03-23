# Project Euler Solutions

Java solutions to [Project Euler](https://projecteuler.net/) problems.

## Overview

This repository contains solutions to the first 10 Project Euler problems, implemented in Java. Each solution is a standalone Java class with a `main` method that can be compiled and run independently.

## Problems Solved

| # | Problem | File | Category |
|---|---------|------|----------|
| 1 | [Multiples of 3 and 5](wiki/problem-001.md) | `Multples.java` | Arithmetic |
| 2 | [Even Fibonacci Numbers](wiki/problem-002.md) | `Fibonacci.java` | Sequences |
| 3 | [Largest Prime Factor](wiki/problem-003.md) | `Prime.java` | Prime Numbers |
| 4 | [Largest Palindrome Product](wiki/problem-004.md) | `Palindrome.java` | Number Theory |
| 5 | [Smallest Multiple](wiki/problem-005.md) | `SmallestMultiple.java` | LCM / Divisibility |
| 6 | [Sum Square Difference](wiki/problem-006.md) | `SumSquareDifference.java` | Arithmetic |
| 7 | [10001st Prime](wiki/problem-007.md) | `Prime1001.java` | Prime Numbers |
| 8 | [Largest Product in a Series](wiki/problem-008.md) | `LargestProduct.java` | Strings / Arrays |
| 9 | [Special Pythagorean Triplet](wiki/problem-009.md) | `Pythagorean.java` | Number Theory |
| 10 | [Summation of Primes](wiki/problem-010.md) | `SumPrimes.java` | Prime Numbers |

## Additional Files

| File | Description |
|------|-------------|
| `ArrayTest.java` | Utility: basic array initialization example |
| `LinkedListArray.java` | Utility: basic `LinkedList` usage example |

## How to Run

### Prerequisites

- **Java JDK 8+** installed on your system.

### Compile and Run a Solution

Each file is a self-contained Java program. To run a solution:

```bash
# Compile
javac <FileName>.java

# Run
java <ClassName>
```

#### Example

```bash
javac Multples.java
java Multples
```

The program will print the answer to the console.

## Project Structure

```
project-euler/
├── README.md                  # This file
├── wiki/                      # Detailed problem write-ups
│   ├── Home.md                # Wiki home / table of contents
│   ├── problem-001.md         # Problem 1: Multiples of 3 and 5
│   ├── problem-002.md         # Problem 2: Even Fibonacci Numbers
│   ├── problem-003.md         # Problem 3: Largest Prime Factor
│   ├── problem-004.md         # Problem 4: Largest Palindrome Product
│   ├── problem-005.md         # Problem 5: Smallest Multiple
│   ├── problem-006.md         # Problem 6: Sum Square Difference
│   ├── problem-007.md         # Problem 7: 10001st Prime
│   ├── problem-008.md         # Problem 8: Largest Product in a Series
│   ├── problem-009.md         # Problem 9: Special Pythagorean Triplet
│   └── problem-010.md         # Problem 10: Summation of Primes
├── Multples.java              # Problem 1
├── Fibonacci.java             # Problem 2
├── Prime.java                 # Problem 3
├── Palindrome.java            # Problem 4
├── SmallestMultiple.java      # Problem 5
├── SumSquareDifference.java   # Problem 6
├── Prime1001.java             # Problem 7
├── LargestProduct.java        # Problem 8
├── Pythagorean.java           # Problem 9
├── SumPrimes.java             # Problem 10
├── ArrayTest.java             # Utility: array example
└── LinkedListArray.java       # Utility: linked list example
```

## Categories at a Glance

- **Arithmetic**: Problems 1, 6
- **Sequences**: Problem 2
- **Prime Numbers**: Problems 3, 7, 10
- **Number Theory**: Problems 4, 9
- **LCM / Divisibility**: Problem 5
- **Strings / Arrays**: Problem 8

## Resources

- [Project Euler Official Site](https://projecteuler.net/)
- [Project Euler Problem Archive](https://projecteuler.net/archives)
- [Java Documentation](https://docs.oracle.com/javase/8/docs/)

## License

This repository is for educational purposes. The problems are sourced from [Project Euler](https://projecteuler.net/).
