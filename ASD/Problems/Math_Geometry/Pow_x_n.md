# Pow(x, n) — LC #50

**Pattern:** Math / Binary Exponentiation  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft  
**Link:** [LeetCode #50](https://leetcode.com/problems/powx-n/)

---

## Problem Statement

Implement `pow(x, n)` which calculates x raised to power n.

### Examples

```
Input: x = 2.0, n = 10    Output: 1024.0
Input: x = 2.0, n = -2    Output: 0.25
```

---

## 🔑 Core Intuition

> "Naive: multiply x, n times → O(N). Fast exponentiation: x^n = (x^(n/2))² if n is even, x · (x^(n/2))² if n is odd. This gives O(log N)."

```
╔══════════════════════════════════════════════╗
║  2^10 = (2^5)²                              ║
║  2^5  = 2 × (2^2)²                         ║
║  2^2  = (2^1)²                              ║
║  2^1  = 2 × (2^0)²                         ║
║  2^0  = 1                                   ║
║                                              ║
║  Only log₂(10) = ~3-4 multiplications!      ║
╚══════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force — O(N)

```cpp
double myPow(double x, int n) {
    long long N = n;
    if (N < 0) { x = 1/x; N = -N; }
    double result = 1;
    for (long long i = 0; i < N; i++) result *= x;
    return result;
}
```

## Approach 2 — Fast Exponentiation (Recursive) — O(log N) ⭐

```cpp
double myPow(double x, int n) {
    long long N = n;
    if (N < 0) { x = 1.0 / x; N = -N; }
    return fastPow(x, N);
}

double fastPow(double x, long long n) {
    if (n == 0) return 1.0;
    double half = fastPow(x, n / 2);
    return n % 2 == 0 ? half * half : half * half * x;
}
```

## Approach 3 — Iterative (Bit manipulation) — O(log N)

```cpp
double myPow(double x, int n) {
    long long N = n;
    if (N < 0) { x = 1.0 / x; N = -N; }
    
    double result = 1.0;
    while (N > 0) {
        if (N & 1) result *= x;  // If current bit is 1
        x *= x;   // Square the base
        N >>= 1;  // Move to next bit
    }
    return result;
}
```

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(N) | O(1) |
| Recursive | O(log N) | O(log N) stack |
| Iterative | O(log N) | O(1) ⭐ |

---

## Similar Problems
- [Sqrt(x) (LC #69)](https://leetcode.com/problems/sqrtx/)
- [Super Pow (LC #372)](https://leetcode.com/problems/super-pow/)
