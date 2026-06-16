# Modular Arithmetic — The Complete Guide

> **Goal:** Master modular arithmetic — the backbone of competitive programming. Nearly every CP problem with large answers asks for "answer mod 10⁹+7". Understand why, learn the rules, and know how to compute modular inverse, power, and combinations.

---

## 0. What Is This & Why Should You Care?

**What is Modular Arithmetic?**

Modular arithmetic is the mathematics of remainders. Instead of working with actual numbers (which can be astronomically large — like 100!), you work with their remainders after dividing by some number (the modulus). Think of it like a clock: after 12 comes 1 again. On a clock, 15 o'clock = 3 o'clock because 15 mod 12 = 3. That's modular arithmetic.

**Why does this matter for CP/DSA?**

This is arguably the MOST frequently needed math topic in competitive programming. Here's why:

1. **Overflow prevention:** Many counting problems have answers that are hundreds of digits long (like "how many ways to tile a 10⁶ × 3 grid?"). These don't fit in any integer type. Instead of using big integers (slow), problems ask you to output `answer mod 10⁹+7`.

2. **Every DP/counting problem:** If a problem says "print the answer modulo 10⁹+7", you need modular arithmetic at every step of your DP transitions — not just at the end.

3. **Division in modular world:** You can't just divide — you need modular inverse. This trips up many beginners.

**When will you use this?**

- **"Print answer mod 10⁹+7"** — literally hundreds of CP problems (any counting/DP problem with large answers)
- **Computing nCr for large n** — need modular inverse of factorials
- **Probability expressed as fractions mod prime** — common in advanced CP
- **Hashing** (polynomial hashing uses mod to keep values bounded)
- **Any problem where intermediate values overflow** — mod keeps things in range

**The practical reality:** If you solve 10 CP problems, probably 4-5 of them need modular arithmetic. It's not optional — it's a fundamental skill you'll use in almost every contest.

---

## 1. What is Modular Arithmetic?

```
a mod m = remainder when a is divided by m

  17 mod 5 = 2    (17 = 3×5 + 2)
  -3 mod 5 = 2    (in math: -3 = -1×5 + 2)
  
  ⚠️ In C++: -3 % 5 = -3 (language-dependent!)
  Fix: ((a % m) + m) % m  → always gives positive remainder

Notation: a ≡ b (mod m) means "a and b have the same remainder mod m"
  17 ≡ 2 (mod 5)
  17 ≡ 12 (mod 5)    (both have remainder 2)
```

---

## 2. Why 10⁹ + 7?

```
┌───────────────────────────────────────────────────────────────┐
│ WHY MOD 10⁹ + 7 (= 1000000007)?                              │
│                                                                │
│ 1. It's PRIME → modular inverse exists for all non-zero       │
│ 2. Fits in 32-bit signed int (< 2³¹ - 1 = 2147483647)       │
│ 3. Two such numbers can multiply without overflow in 64-bit:  │
│    (10⁹+7)² ≈ 10¹⁸ < 2⁶³ ≈ 9.2 × 10¹⁸                     │
│ 4. Large enough to distinguish random answers                 │
└───────────────────────────────────────────────────────────────┘

const int MOD = 1e9 + 7;
```

---

## 3. Fundamental Properties (Mod Distributes Over +, -, ×)

```
┌─────────────────────────────────────────────────────────────────┐
│ SAFE OPERATIONS — mod distributes:                               │
│                                                                   │
│ (a + b) mod m = ((a mod m) + (b mod m)) mod m                   │
│ (a - b) mod m = ((a mod m) - (b mod m) + m) mod m              │
│ (a × b) mod m = ((a mod m) × (b mod m)) mod m                  │
│                                                                   │
│ ⚠️ DIVISION IS DIFFERENT:                                        │
│ (a / b) mod m ≠ (a mod m) / (b mod m)  ← WRONG!               │
│ (a / b) mod m = (a × b⁻¹) mod m       ← need modular inverse  │
└─────────────────────────────────────────────────────────────────┘
```

```cpp
// Safe modular operations
long long modAdd(long long a, long long b, long long m) {
    return ((a % m) + (b % m)) % m;
}

long long modSub(long long a, long long b, long long m) {
    return ((a % m) - (b % m) + m) % m;  // +m to handle negatives
}

long long modMul(long long a, long long b, long long m) {
    return ((a % m) * (b % m)) % m;
}
```

---

## 4. Modular Exponentiation (Binary / Fast Power)

> Compute a^n mod m in O(log n) using repeated squaring.

```
Naïve: a × a × a × ... (n times) → O(n) → TOO SLOW for n = 10¹⁸

Binary exponentiation idea:
  a¹³ = a^(1101₂) = a⁸ × a⁴ × a¹

  Instead of 13 multiplications, we need only 4:
  a → a² → a⁴ → a⁸  (square repeatedly)
  Then multiply the ones where the bit is set.
```

```cpp
long long power(long long base, long long exp, long long mod) {
    long long result = 1;
    base %= mod;
    while (exp > 0) {
        if (exp & 1)                         // if current bit is set
            result = result * base % mod;
        base = base * base % mod;            // square the base
        exp >>= 1;                           // move to next bit
    }
    return result;
}
```

**Visual trace: 3⁷ mod 11**
```
exp = 7 = 111₂
Step 1: bit=1 → result = 1×3 = 3,      base = 3²=9,   exp=011
Step 2: bit=1 → result = 3×9 = 27→5,   base = 9²=81→4, exp=01  
Step 3: bit=1 → result = 5×4 = 20→9,   base = 4²=16→5, exp=0
Answer: 3⁷ mod 11 = 9  ✓ (3⁷=2187, 2187/11=198 r 9)
```

---

## 5. Modular Inverse

> **a⁻¹ mod m** = the number x such that (a × x) ≡ 1 (mod m)

```
Example: 3⁻¹ mod 7 = ?
  3 × x ≡ 1 (mod 7)
  Try x=5: 3×5 = 15 = 2×7 + 1 → 15 mod 7 = 1 ✓
  So 3⁻¹ mod 7 = 5

When does a⁻¹ mod m exist?
  ⟺ GCD(a, m) = 1  (a and m must be coprime)
  If m is prime, inverse exists for all a ≠ 0 (mod m)
```

### Method 1: Fermat's Little Theorem (when m is prime)

```
If m is prime: a⁻¹ ≡ a^(m-2) (mod m)

Why? Fermat: a^(m-1) ≡ 1 (mod m)
  → a × a^(m-2) ≡ 1 (mod m)
  → a^(m-2) is the inverse!
```

```cpp
// Modular inverse using Fermat's theorem (m must be prime)
long long modInverse(long long a, long long m) {
    return power(a, m - 2, m);  // a^(m-2) mod m
}
```

### Method 2: Extended Euclidean (works for any m where GCD(a,m)=1)

```cpp
// Using Extended GCD: find x such that ax + my = 1
long long modInverse(long long a, long long m) {
    long long x, y;
    long long g = extGcd(a, m, x, y);
    if (g != 1) return -1;  // inverse doesn't exist
    return (x % m + m) % m;
}
```

### Method 3: Precompute Inverses 1 to N

```cpp
// Compute all inverses from 1..n in O(n)
// Uses: inv[i] = -(m/i) * inv[m%i] mod m
vector<long long> computeInverses(int n, long long m) {
    vector<long long> inv(n + 1);
    inv[1] = 1;
    for (int i = 2; i <= n; i++)
        inv[i] = (m - (m / i) * inv[m % i] % m) % m;
    return inv;
}
// Proof: m = (m/i)*i + (m%i)
//   → 0 ≡ (m/i)*i + (m%i)  (mod m)
//   → i⁻¹ ≡ -(m/i) * (m%i)⁻¹  (mod m)
```

---

## 6. Modular Division

```
To compute (a / b) mod m:
  1. Find b⁻¹ mod m (modular inverse of b)
  2. Compute (a × b⁻¹) mod m

Example: (14 / 3) mod 7
  Can't do 14/3 directly!
  3⁻¹ mod 7 = 5 (from above)
  14 × 5 mod 7 = 70 mod 7 = 0
  
  Verify: 14/3 is not an integer... but in modular world:
  We need x such that 3x ≡ 14 (mod 7)
  14 mod 7 = 0, so 3x ≡ 0 (mod 7) → x = 0 or 7 → x mod 7 = 0 ✓
```

---

## 7. Chinese Remainder Theorem (CRT)

> Solve a system of simultaneous congruences with coprime moduli.

```
Problem: Find x such that:
  x ≡ a₁ (mod m₁)
  x ≡ a₂ (mod m₂)
  ...
  x ≡ aₖ (mod mₖ)

  where all mᵢ are pairwise coprime.

CRT guarantees: A UNIQUE solution exists modulo M = m₁ × m₂ × ... × mₖ
```

**Example:**
```
x ≡ 2 (mod 3)    → x = 2, 5, 8, 11, 14, 17, 20, 23, ...
x ≡ 3 (mod 5)    → x = 3, 8, 13, 18, 23, ...
x ≡ 2 (mod 7)    → x = 2, 9, 16, 23, ...

Solution: x = 23  (unique mod 3×5×7 = 105)
General solution: x = 23 + 105k
```

**Algorithm:**
```
M = m₁ × m₂ × ... × mₖ
For each i:
  Mᵢ = M / mᵢ
  yᵢ = Mᵢ⁻¹ mod mᵢ  (using Extended GCD)

x = Σ (aᵢ × Mᵢ × yᵢ) mod M
```

```cpp
// CRT for two congruences: x ≡ a1 (mod m1), x ≡ a2 (mod m2)
// Returns {x, lcm(m1, m2)} or {-1, -1} if no solution
pair<long long, long long> crt(long long a1, long long m1, 
                                long long a2, long long m2) {
    long long g, p, q;
    g = extGcd(m1, m2, p, q);
    if ((a2 - a1) % g != 0) return {-1, -1};  // no solution
    
    long long lcm = m1 / g * m2;
    long long x = (a1 + m1 * ((a2 - a1) / g % (m2 / g) * p % (m2 / g))) % lcm;
    return {(x + lcm) % lcm, lcm};
}
```

---

## 8. Common Pitfalls & Tips

```
┌───────────────────────────────────────────────────────────────┐
│ PITFALL                        │ FIX                          │
├───────────────────────────────────────────────────────────────┤
│ Negative mod in C++            │ ((a%m)+m)%m                  │
│ Overflow in a*b                │ Use long long everywhere     │
│ Forgot to mod intermediate     │ Mod AFTER every +, -, ×     │
│ Division without inverse       │ Use modInverse(b, m)         │
│ Inverse when GCD≠1             │ Inverse doesn't exist!       │
│ Subtraction goes negative      │ Add m before mod             │
│ Exponent too large             │ Use fast power O(log n)      │
└───────────────────────────────────────────────────────────────┘
```

### Template for MOD problems

```cpp
const long long MOD = 1e9 + 7;

long long mod(long long x) { return ((x % MOD) + MOD) % MOD; }
long long add(long long a, long long b) { return mod(mod(a) + mod(b)); }
long long sub(long long a, long long b) { return mod(mod(a) - mod(b) + MOD); }
long long mul(long long a, long long b) { return mod(mod(a) * mod(b)); }
long long pw(long long base, long long exp) {
    long long res = 1; base = mod(base);
    while (exp > 0) {
        if (exp & 1) res = mul(res, base);
        base = mul(base, base);
        exp >>= 1;
    }
    return res;
}
long long inv(long long a) { return pw(a, MOD - 2); }
long long dvd(long long a, long long b) { return mul(a, inv(b)); }
```

---

## 9. Useful Modular Identities

```
(a + b) mod m = ((a mod m) + (b mod m)) mod m
(a × b) mod m = ((a mod m) × (b mod m)) mod m
a^(b mod φ(m)) ≡ a^b (mod m)       when GCD(a,m)=1  (Euler's theorem)
(a^b) mod m: use fast power, mod at each step

Wilson's Theorem: (p-1)! ≡ -1 (mod p) for prime p
Lucas' Theorem: C(n,r) mod p = Π C(nᵢ, rᵢ) mod p
  where n = n₀ + n₁p + n₂p² + ... (base-p digits)
```

---

## 10. Modular Arithmetic in DP/Counting

Typical pattern in CP problems:

```cpp
// Count number of ways (DP) mod 10^9+7
int solve(int n) {
    vector<long long> dp(n + 1, 0);
    dp[0] = 1;  // base case
    
    for (int i = 1; i <= n; i++) {
        // transitions
        dp[i] = (dp[i-1] + dp[i-2]) % MOD;  // mod at every step!
    }
    return dp[n];
}

// If transition involves division (e.g., probability-like DP):
dp[i] = mul(dp[i-1], inv(something));
```

---

## 11. Summary — Quick Reference

```
┌──────────────────────────────────────────────────────────────┐
│ OPERATION              │ FORMULA                │ WHEN        │
├──────────────────────────────────────────────────────────────┤
│ a + b (mod m)          │ (a+b) % m             │ Always      │
│ a - b (mod m)          │ (a-b+m) % m           │ Always      │
│ a × b (mod m)          │ (a*b) % m             │ Always      │
│ a / b (mod m)          │ a × b⁻¹ % m           │ GCD(b,m)=1 │
│ a⁻¹ (mod prime p)      │ a^(p-2) mod p         │ p is prime  │
│ a⁻¹ (mod m)            │ Extended GCD           │ GCD(a,m)=1 │
│ a^n (mod m)            │ Binary exponentiation  │ Always      │
│ CRT                    │ System of congruences  │ Coprime mod │
└──────────────────────────────────────────────────────────────┘
```

---

## Related Topics

- [Number Theory](./Number_Theory.md) — GCD, Extended GCD (needed for inverse)
- [Prime Numbers & Sieve](./Prime_Numbers_Sieve.md) — primality of modulus
- [Combinatorics](./Combinatorics.md) — nCr mod p, Lucas' theorem
- [Binary Exponentiation](./Binary_Exponentiation.md) — fast power in detail
