# Prime Numbers & Sieve of Eratosthenes

> **Goal:** Master prime number theory, efficient primality testing, the Sieve of Eratosthenes and its variants, prime factorization, divisor enumeration, and all the related techniques that appear constantly in CP.

---

## 0. What Is This & Why Should You Care?

**What are Prime Numbers and Sieves?**

Prime numbers are the "atoms" of integers — every number is built by multiplying primes together (Fundamental Theorem of Arithmetic). A sieve is an efficient algorithm to find ALL primes up to a limit by systematically eliminating non-primes. Think of it like a filter: start with all numbers, then cross out multiples of 2, then 3, then 5... whatever survives is prime.

**Why does this matter for CP/DSA?**

Primes and factorization are everywhere in competitive programming because:

1. **Factorization unlocks many problems:** When a problem involves divisors, GCD, LCM, or multiplicative functions, you need to break numbers into their prime components. The structure of a number is fully determined by its prime factorization.

2. **Modular arithmetic requires primes:** The modulus 10⁹+7 is prime specifically so that modular inverse exists. Many formulas (Fermat's theorem, Lucas' theorem) only work with prime moduli.

3. **Counting divisors/factors:** "How many numbers divide N?" or "Sum of all divisors of N" — these require factorization. The sieve gives you fast factorization for all numbers up to N.

4. **Number-theoretic problems:** Many contest problems directly ask about primes — "count primes in range", "find prime factorization", "is it possible if GCD must equal X?"

**When will you use this?**

- **"Count/find primes up to N"** → Sieve of Eratosthenes
- **"Find prime factorization of N"** → Trial division O(√N) or precomputed SPF sieve
- **"How many divisors does N have?"** → Factorize, then use τ(n) formula
- **"What's the sum of all divisors?"** → Factorize, then use σ(n) formula
- **"Find primes in a large range [L, R]"** → Segmented sieve
- **"Is this huge number (10¹⁸) prime?"** → Miller-Rabin
- **"Factorize a huge number"** → Pollard's Rho
- **"Compute nCr mod p"** → Need to know p is prime (for Fermat's inverse)
- **"Trailing zeros in n!"** → Legendre's formula (count factor 5)

**Real problem examples:**
- LC #204 "Count Primes" → Direct sieve application
- "Find number of integers in [1,N] coprime to K" → Factorize K, use inclusion-exclusion
- "Maximum GCD pair in array" → Sieve-like approach counting multiples
- "Distinct prime factors of product of array" → Factorize each element

---

## 1. Prime Number Basics

```
A prime number p > 1 has exactly two divisors: 1 and itself.

First primes: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, ...

Key facts:
  • 2 is the ONLY even prime
  • 1 is NOT prime (by convention)
  • Every integer n > 1 is either prime or a product of primes (FTA)
  • π(n) ≈ n / ln(n)  (prime counting function — ~7.8% of numbers ≤ 10⁶ are prime)
  • There are 78,498 primes below 10⁶
  • There are 5,761,455 primes below 10⁸
```

---

## 2. Primality Testing — O(√n)

> **🔑 Key insight:** If n has a factor d > √n, then n/d < √n is also a factor. So we only need to check up to √n.

```cpp
bool isPrime(long long n) {
    if (n < 2) return false;
    if (n == 2 || n == 3) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    // All primes > 3 are of form 6k±1
    for (long long i = 5; i * i <= n; i += 6) {
        if (n % i == 0 || n % (i + 2) == 0)
            return false;
    }
    return true;
}
```

**Why check only 6k±1?**
```
Every integer is of the form: 6k, 6k+1, 6k+2, 6k+3, 6k+4, 6k+5
  6k   → divisible by 6
  6k+2 → divisible by 2
  6k+3 → divisible by 3
  6k+4 → divisible by 2
  Only 6k+1 and 6k+5 (= 6(k+1)-1) can be prime!
  → Check i and i+2, increment by 6
```

---

## 3. Sieve of Eratosthenes — O(n log log n)

> Mark all composite numbers by iterating through primes and crossing out their multiples.

```
Sieve for n = 30:

Start:  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30

p=2:    2  3  ×  5  ×  7  ×  9  × 11  × 13  × 15  × 17  × 19  × 21  × 23  × 25  × 27  × 29  ×
p=3:    2  3     5     7     ×    11    13    ×    17    19    ×    23    25    ×    29    
p=5:    2  3     5     7          11    13         17    19         23    ×         29

Remaining unmarked numbers = PRIMES: {2, 3, 5, 7, 11, 13, 17, 19, 23, 29}
```

```cpp
// Standard Sieve of Eratosthenes
vector<bool> sieve(int n) {
    vector<bool> is_prime(n + 1, true);
    is_prime[0] = is_prime[1] = false;
    
    for (int i = 2; i * i <= n; i++) {
        if (is_prime[i]) {
            // Mark multiples of i starting from i²
            // (smaller multiples already marked by smaller primes)
            for (int j = i * i; j <= n; j += i)
                is_prime[j] = false;
        }
    }
    return is_prime;
}

// Collect primes into a list
vector<int> getPrimes(int n) {
    auto is_prime = sieve(n);
    vector<int> primes;
    for (int i = 2; i <= n; i++)
        if (is_prime[i]) primes.push_back(i);
    return primes;
}
```

**Why start from i²?** All multiples i×2, i×3, ..., i×(i-1) have already been crossed out by the smaller prime factor.

**Complexity:** O(n log log n) — nearly linear!

---

## 4. Sieve Variants

### Linear Sieve — O(n) (each composite marked exactly once)

```cpp
// Linear sieve: also stores smallest prime factor (SPF) for each number
vector<int> spf;  // smallest prime factor
vector<int> primes;

void linearSieve(int n) {
    spf.assign(n + 1, 0);
    for (int i = 2; i <= n; i++) {
        if (spf[i] == 0) {  // i is prime
            spf[i] = i;
            primes.push_back(i);
        }
        for (int j = 0; j < primes.size() && primes[j] <= spf[i] && i * primes[j] <= n; j++) {
            spf[i * primes[j]] = primes[j];
        }
    }
}
```

> With SPF, you can factorize any number ≤ n in O(log n):

```cpp
// Factorize using precomputed SPF
vector<pair<int,int>> factorize(int n) {
    vector<pair<int,int>> factors;
    while (n > 1) {
        int p = spf[n], cnt = 0;
        while (n % p == 0) { n /= p; cnt++; }
        factors.push_back({p, cnt});
    }
    return factors;
}
```

### Segmented Sieve — For large ranges [L, R]

When you need primes in a range [L, R] where R can be up to 10¹² but R-L ≤ 10⁶:

```cpp
// Step 1: Sieve primes up to √R
// Step 2: Use those primes to mark composites in [L, R]
vector<bool> segmentedSieve(long long L, long long R) {
    int limit = sqrt(R) + 1;
    auto small_primes = getPrimes(limit);
    
    vector<bool> is_prime(R - L + 1, true);
    if (L == 1) is_prime[0] = false;  // 1 is not prime
    
    for (int p : small_primes) {
        // First multiple of p in [L, R]
        long long start = max((long long)p * p, ((L + p - 1) / p) * p);
        for (long long j = start; j <= R; j += p)
            is_prime[j - L] = false;
    }
    return is_prime;
}
```

---

## 5. Prime Factorization — O(√n)

```
Fundamental Theorem of Arithmetic:
  Every integer n > 1 has a UNIQUE prime factorization:
  n = p₁^a₁ × p₂^a₂ × ... × pₖ^aₖ

Examples:
  360 = 2³ × 3² × 5¹
  84  = 2² × 3¹ × 7¹
  13  = 13¹ (prime itself)
```

```cpp
// Trial division factorization O(√n)
vector<pair<long long, int>> factorize(long long n) {
    vector<pair<long long, int>> factors;
    for (long long d = 2; d * d <= n; d++) {
        if (n % d == 0) {
            int count = 0;
            while (n % d == 0) { n /= d; count++; }
            factors.push_back({d, count});
        }
    }
    if (n > 1) factors.push_back({n, 1});  // remaining prime factor
    return factors;
}
```

---

## 6. Counting & Enumerating Divisors

### Number of Divisors — τ(n)

```
If n = p₁^a₁ × p₂^a₂ × ... × pₖ^aₖ, then:
  τ(n) = (a₁+1) × (a₂+1) × ... × (aₖ+1)

Example: n = 360 = 2³ × 3² × 5¹
  τ(360) = (3+1)(2+1)(1+1) = 4 × 3 × 2 = 24 divisors

Why? Each divisor picks exponent 0..aᵢ for each prime pᵢ
```

### Sum of Divisors — σ(n)

```
σ(n) = Π (pᵢ^(aᵢ+1) - 1) / (pᵢ - 1)

Example: σ(12) = σ(2²×3¹) = (2³-1)/(2-1) × (3²-1)/(3-1) = 7 × 4 = 28
  Divisors of 12: 1+2+3+4+6+12 = 28 ✓
```

### Enumerate All Divisors — O(√n)

```cpp
vector<long long> getDivisors(long long n) {
    vector<long long> divisors;
    for (long long d = 1; d * d <= n; d++) {
        if (n % d == 0) {
            divisors.push_back(d);
            if (d != n / d) divisors.push_back(n / d);
        }
    }
    sort(divisors.begin(), divisors.end());
    return divisors;
}
```

### Sieve-Based: Count Divisors for All Numbers 1..N — O(N log N)

```cpp
vector<int> divisorCount(int N) {
    vector<int> cnt(N + 1, 0);
    for (int d = 1; d <= N; d++)        // for each potential divisor
        for (int j = d; j <= N; j += d) // mark all its multiples
            cnt[j]++;
    return cnt;
}
```

---

## 7. Sieve of Smallest/Largest Prime Factor

```cpp
// Precompute smallest prime factor for all numbers 1..N
vector<int> computeSPF(int N) {
    vector<int> spf(N + 1);
    iota(spf.begin(), spf.end(), 0);  // spf[i] = i initially
    for (int i = 2; i * i <= N; i++) {
        if (spf[i] == i) {  // i is prime
            for (int j = i * i; j <= N; j += i)
                if (spf[j] == j) spf[j] = i;  // mark with smallest prime
        }
    }
    return spf;
}
```

---

## 8. Prime Counting & Goldbach-Related

```
┌───────────────────────────────────────────────────────────────┐
│ USEFUL PRIME FACTS FOR CP:                                     │
│                                                                │
│ • Prime gap: consecutive primes p, q → q-p is small           │
│   (< 300 for primes up to 10⁹)                               │
│                                                                │
│ • Goldbach's conjecture: every even n > 2 = sum of 2 primes  │
│   (unproven but verified up to 4×10¹⁸)                       │
│                                                                │
│ • Bertrand's postulate: for any n≥1, exists prime p            │
│   with n < p ≤ 2n                                             │
│                                                                │
│ • Largest prime factor of n: at most one prime > √n           │
│                                                                │
│ • Number of distinct prime factors: ω(n) ≤ log₂(n)           │
│   (for n ≤ 10⁹, at most ~9 distinct primes)                  │
└───────────────────────────────────────────────────────────────┘
```

---

## 9. Miller-Rabin Primality Test (for large numbers)

> Probabilistic test, but deterministic for numbers < 3.2×10¹⁸ using specific witnesses.

```cpp
// Deterministic Miller-Rabin for n < 3.2 × 10¹⁸
bool millerRabin(long long n) {
    if (n < 2) return false;
    if (n == 2 || n == 3) return true;
    if (n % 2 == 0) return false;
    
    // Write n-1 = d × 2^r
    long long d = n - 1;
    int r = 0;
    while (d % 2 == 0) { d /= 2; r++; }
    
    // Test with these witnesses (covers all n < 3.2×10¹⁸)
    for (long long a : {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}) {
        if (a >= n) continue;
        long long x = power(a, d, n);  // a^d mod n (use __int128 for mul)
        if (x == 1 || x == n - 1) continue;
        bool composite = true;
        for (int i = 0; i < r - 1; i++) {
            x = (__int128)x * x % n;
            if (x == n - 1) { composite = false; break; }
        }
        if (composite) return false;
    }
    return true;
}
```

---

## 10. Pollard's Rho — Factorize Large Numbers

> When n is too large for trial division (e.g., up to 10¹⁸), use Pollard's Rho + Miller-Rabin.

```cpp
// Simplified Pollard's Rho
long long pollardRho(long long n) {
    if (n % 2 == 0) return 2;
    long long x = rand() % (n - 2) + 2;
    long long y = x;
    long long c = rand() % (n - 1) + 1;
    long long d = 1;
    
    while (d == 1) {
        x = ((__int128)x * x + c) % n;
        y = ((__int128)y * y + c) % n;
        y = ((__int128)y * y + c) % n;
        d = __gcd(abs(x - y), n);
    }
    return d == n ? pollardRho(n) : d;
}

// Full factorization using Pollard's Rho
map<long long, int> fullFactorize(long long n) {
    map<long long, int> factors;
    queue<long long> q;
    q.push(n);
    while (!q.empty()) {
        long long x = q.front(); q.pop();
        if (x == 1) continue;
        if (millerRabin(x)) { factors[x]++; continue; }
        long long d = pollardRho(x);
        q.push(d);
        q.push(x / d);
    }
    return factors;
}
```

---

## 11. Common CP Applications

| Problem Type | Technique |
|---|---|
| "Is n prime?" (n ≤ 10⁶) | O(√n) trial division |
| "Is n prime?" (n ≤ 10¹⁸) | Miller-Rabin |
| "All primes up to N" (N ≤ 10⁷) | Sieve of Eratosthenes |
| "Primes in range [L, R]" (R large) | Segmented Sieve |
| "Factorize n" (n ≤ 10⁷, many queries) | SPF Sieve + O(log n) per query |
| "Factorize n" (n ≤ 10¹⁸) | Pollard's Rho |
| "Count divisors of n" | τ(n) from factorization |
| "Sum of divisors" | σ(n) formula |
| "Numbers with exactly k divisors" | Sieve + count |
| "GCD of array" | Relates to prime factorization |
| "nCr mod p" | Need p to be prime (Fermat/Lucas) |

---

## 12. Summary — Quick Reference

```
┌──────────────────────────────────────────────────────────────────┐
│ ALGORITHM              │ RANGE         │ COMPLEXITY              │
├──────────────────────────────────────────────────────────────────┤
│ Trial division         │ single n≤10¹² │ O(√n)                  │
│ Sieve of Eratosthenes  │ all ≤ N       │ O(N log log N)         │
│ Linear Sieve (+SPF)    │ all ≤ N       │ O(N)                   │
│ Segmented Sieve        │ [L, R]        │ O((R-L+1) log log R)   │
│ Miller-Rabin           │ single n≤10¹⁸ │ O(k log² n)            │
│ Pollard's Rho          │ factorize ≤10¹⁸│ O(n^(1/4)) expected   │
│ Divisor enumeration    │ single n      │ O(√n)                  │
│ Divisor count sieve    │ all ≤ N       │ O(N log N)             │
└──────────────────────────────────────────────────────────────────┘
```

---

## Related Topics

- [Number Theory](./Number_Theory.md) — GCD uses prime factorization
- [Modular Arithmetic](./Modular_Arithmetic.md) — prime moduli for inverse
- [Combinatorics](./Combinatorics.md) — Legendre's formula for p in n!
- [Binary Exponentiation](./Binary_Exponentiation.md) — used in Miller-Rabin
