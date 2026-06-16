# Combinatorics — Counting, Permutations, Combinations & Beyond

> **Goal:** Master combinatorial counting — from basic permutations/combinations to advanced topics like Catalan numbers, inclusion-exclusion, and Stars & Bars. These appear in nearly every CP problem involving "count the number of ways."

---

## 0. What Is This & Why Should You Care?

**What is Combinatorics?**

Combinatorics is the mathematics of COUNTING — figuring out "how many ways" something can happen without listing every possibility. It gives you formulas and principles to compute counts that would take years to enumerate by hand. When a problem asks "in how many ways can you...", that's combinatorics.

**Why does this matter for CP/DSA?**

"Count the number of ways" is one of the most common problem types in competitive programming. You'll see it in:

1. **DP problems:** Most DP counting problems have transitions that are fundamentally combinatorial ("how many ways to fill this state from previous states?")

2. **Direct counting problems:** "How many valid parentheses sequences of length 2n?" (Catalan). "How many subsets of size k?" (nCr). "How many ways to distribute items?" (Stars & Bars).

3. **Probability problems:** Probability = favorable/total, and both numerator and denominator require counting.

4. **Inclusion-exclusion:** When direct counting is hard, count what you DON'T want and subtract. This pattern solves "at least one", "none of", "not all" constraints.

**When will you use this?**

- **"How many ways to choose k items from n?"** → C(n,k)
- **"How many ways to arrange/order items?"** → P(n,k) or n!
- **"Distribute n identical items into k distinct boxes"** → Stars & Bars
- **"Count valid parentheses / BSTs / grid paths below diagonal"** → Catalan numbers
- **"Count arrangements where NO item is in original position"** → Derangements
- **"Count things satisfying at-least-one of multiple conditions"** → Inclusion-exclusion
- **"Power of prime p in n!"** → Legendre's formula
- **"nCr mod small prime p with huge n"** → Lucas' theorem

**The mental model:** Combinatorics gives you CLOSED-FORM FORMULAS that replace brute-force enumeration. Instead of generating all 2ⁿ subsets and counting valid ones (exponential), you compute C(n,k) in O(1) with precomputation. That's the power — turning exponential problems into polynomial ones.

---

## 1. Fundamental Counting Principles

```
┌──────────────────────────────────────────────────────────────┐
│ RULE OF PRODUCT (AND):                                        │
│   If task A has m ways AND task B has n ways (independently), │
│   total ways = m × n                                          │
│                                                               │
│ RULE OF SUM (OR):                                            │
│   If task A has m ways OR task B has n ways (mutually         │
│   exclusive), total ways = m + n                             │
│                                                               │
│ COMPLEMENT COUNTING:                                          │
│   Count(desired) = Count(total) - Count(undesired)           │
│   Often MUCH easier than counting directly!                  │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. Permutations (Order Matters)

```
P(n, r) = n! / (n-r)!  = number of ways to arrange r items from n

  P(5, 3) = 5! / 2! = 60
  → pick 3 from 5 in order: 5 × 4 × 3 = 60

Full permutation: P(n, n) = n!
  → arrange all n items: n × (n-1) × ... × 1

Permutations with repetition:
  n items, where item i repeats rᵢ times:
  Total arrangements = n! / (r₁! × r₂! × ... × rₖ!)

  Example: "MISSISSIPPI" has 11 letters (M:1, I:4, S:4, P:2)
  Arrangements = 11! / (1! × 4! × 4! × 2!) = 34,650
```

```cpp
// Compute n! mod p
long long factorial(int n, long long mod) {
    long long result = 1;
    for (int i = 2; i <= n; i++)
        result = result * i % mod;
    return result;
}

// Precompute factorials and inverse factorials
vector<long long> fact, inv_fact;
void precompute(int n, long long mod) {
    fact.resize(n + 1);
    inv_fact.resize(n + 1);
    fact[0] = 1;
    for (int i = 1; i <= n; i++)
        fact[i] = fact[i-1] * i % mod;
    inv_fact[n] = power(fact[n], mod - 2, mod);  // Fermat's inverse
    for (int i = n - 1; i >= 0; i--)
        inv_fact[i] = inv_fact[i+1] * (i+1) % mod;
}
```

---

## 3. Combinations (Order Doesn't Matter)

```
C(n, r) = n! / (r! × (n-r)!)  = "n choose r"

  C(5, 3) = 5! / (3! × 2!) = 10
  → choose 3 from 5 (order irrelevant)

Key properties:
  C(n, 0) = C(n, n) = 1
  C(n, 1) = C(n, n-1) = n
  C(n, r) = C(n, n-r)           (symmetry)
  C(n, r) = C(n-1, r-1) + C(n-1, r)  (Pascal's identity)
  Σ C(n, r) for r=0..n = 2ⁿ    (all subsets)
```

```cpp
// nCr mod p (using precomputed factorials)
long long nCr(int n, int r, long long mod) {
    if (r < 0 || r > n) return 0;
    return fact[n] % mod * inv_fact[r] % mod * inv_fact[n-r] % mod;
}
```

---

## 4. Pascal's Triangle

```
Row 0:          1
Row 1:        1   1
Row 2:      1   2   1
Row 3:    1   3   3   1
Row 4:  1   4   6   4   1
Row 5: 1  5  10  10  5   1

C(n, r) = entry at row n, position r
Each entry = sum of two entries above it

Pascal's Identity: C(n, r) = C(n-1, r-1) + C(n-1, r)
  → "Does the nth item go in the selection or not?"
  → If yes: choose r-1 from remaining n-1 = C(n-1, r-1)
  → If no:  choose r from remaining n-1 = C(n-1, r)
```

```cpp
// Build Pascal's triangle (useful when mod is NOT prime)
vector<vector<long long>> pascal(int n) {
    vector<vector<long long>> C(n + 1, vector<long long>(n + 1, 0));
    for (int i = 0; i <= n; i++) {
        C[i][0] = 1;
        for (int j = 1; j <= i; j++)
            C[i][j] = (C[i-1][j-1] + C[i-1][j]) % MOD;
    }
    return C;
}
```

---

## 5. Stars and Bars (Balls in Boxes)

> Distribute n identical balls into k distinct boxes.

```
┌──────────────────────────────────────────────────────────────┐
│ NON-NEGATIVE solutions to x₁ + x₂ + ... + xₖ = n:          │
│   C(n + k - 1, k - 1)                                       │
│                                                               │
│ POSITIVE solutions (each xᵢ ≥ 1):                            │
│   C(n - 1, k - 1)    (substitute yᵢ = xᵢ - 1)              │
│                                                               │
│ With upper bounds (xᵢ ≤ bᵢ): use inclusion-exclusion        │
└──────────────────────────────────────────────────────────────┘

Visualization (n=5, k=3):
  ★ ★ | ★ ★ | ★    → (2, 2, 1)
  ★ ★ ★ | | ★ ★    → (3, 0, 2)
  | ★ ★ ★ ★ ★ |    → (0, 5, 0)

  Place k-1=2 bars among n+k-1=7 positions → C(7, 2) = 21 ways
```

---

## 6. Inclusion-Exclusion Principle

```
|A₁ ∪ A₂ ∪ ... ∪ Aₙ| = Σ|Aᵢ| - Σ|Aᵢ∩Aⱼ| + Σ|Aᵢ∩Aⱼ∩Aₖ| - ...

For two sets:
  |A ∪ B| = |A| + |B| - |A ∩ B|

For three sets:
  |A ∪ B ∪ C| = |A| + |B| + |C| - |A∩B| - |A∩C| - |B∩C| + |A∩B∩C|
```

**Classic application: Count integers in [1, n] divisible by at least one of p₁, p₂, ..., pₖ:**

```cpp
// Count numbers in [1, n] divisible by at least one prime in the set
long long countDivisible(long long n, vector<int>& primes) {
    int k = primes.size();
    long long result = 0;
    
    // Iterate over all 2^k subsets
    for (int mask = 1; mask < (1 << k); mask++) {
        long long product = 1;
        int bits = __builtin_popcount(mask);
        for (int i = 0; i < k; i++)
            if (mask & (1 << i)) product *= primes[i];
        
        if (bits % 2 == 1) result += n / product;   // add
        else                result -= n / product;   // subtract
    }
    return result;
}
```

**Derangements (permutations with no fixed points):**
```
D(n) = n! × Σ (-1)^k / k!  for k = 0..n
     = n! × (1 - 1/1! + 1/2! - 1/3! + ... + (-1)ⁿ/n!)

D(0) = 1, D(1) = 0, D(2) = 1, D(3) = 2, D(4) = 9, D(5) = 44

Recurrence: D(n) = (n-1) × (D(n-1) + D(n-2))
  → D(n) / n! ≈ 1/e ≈ 0.3679...
```

```cpp
// Compute derangements mod p
long long derangement(int n, long long mod) {
    if (n == 0) return 1;
    if (n == 1) return 0;
    long long prev2 = 1, prev1 = 0;
    for (int i = 2; i <= n; i++) {
        long long curr = (i - 1) * ((prev1 + prev2) % mod) % mod;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

---

## 7. Catalan Numbers

> One of the most important sequences in combinatorics. Appears in MANY different counting problems.

```
C₀ = 1, C₁ = 1, C₂ = 2, C₃ = 5, C₄ = 14, C₅ = 42, C₆ = 132, ...

Formula: Cₙ = C(2n, n) / (n+1) = C(2n, n) - C(2n, n+1)

Recurrence: Cₙ = Σ Cᵢ × Cₙ₋₁₋ᵢ  for i = 0..n-1
           (split at root/middle point)
```

**What Catalan numbers count (all equal Cₙ):**

```
┌──────────────────────────────────────────────────────────────┐
│ 1. Valid parentheses: balanced sequences of n pairs          │
│    n=3: ((())), (()()), (())(), ()(()), ()()() → C₃=5      │
│                                                              │
│ 2. Binary trees: structurally different trees with n+1 leaves│
│                                                              │
│ 3. Triangulations: ways to cut a (n+2)-gon into triangles   │
│                                                              │
│ 4. Paths: grid paths from (0,0) to (n,n) staying below      │
│    diagonal (Dyck paths)                                     │
│                                                              │
│ 5. Stack-sortable: permutations sortable by a single stack  │
│                                                              │
│ 6. BSTs: structurally different BSTs with n nodes            │
│                                                              │
│ 7. Mountain ranges: non-crossing mountain profiles with      │
│    n up-strokes and n down-strokes                          │
└──────────────────────────────────────────────────────────────┘
```

```cpp
// Catalan number mod p
long long catalan(int n, long long mod) {
    // C(2n, n) / (n+1) = C(2n, n) * inverse(n+1)
    return nCr(2*n, n, mod) * power(n + 1, mod - 2, mod) % mod;
}
```

---

## 8. Binomial Theorem & Identities

```
(x + y)ⁿ = Σ C(n, k) × xᵏ × yⁿ⁻ᵏ  for k = 0..n

Useful special cases:
  (1 + 1)ⁿ = 2ⁿ = Σ C(n, k)          (sum of row n)
  (1 - 1)ⁿ = 0  = Σ (-1)ᵏ C(n, k)    (alternating sum = 0)

Vandermonde's Identity:
  C(m+n, r) = Σ C(m, k) × C(n, r-k) for k = 0..r

Hockey Stick Identity:
  C(r,r) + C(r+1,r) + ... + C(n,r) = C(n+1, r+1)
  → Sum of a diagonal in Pascal's triangle = entry below-right
```

---

## 9. Lucas' Theorem (nCr mod small prime p)

> When p is small (say ≤ 10⁵) and n is huge, use Lucas' theorem.

```
Lucas' Theorem: C(n, r) mod p = Π C(nᵢ, rᵢ) mod p
  where n = n₀ + n₁p + n₂p² + ...  (base-p representation)
  and   r = r₀ + r₁p + r₂p² + ...

If any rᵢ > nᵢ, then C(n, r) mod p = 0
```

```cpp
// Lucas theorem for C(n, r) mod p (p must be prime, p small)
long long lucas(long long n, long long r, int p) {
    if (r == 0) return 1;
    long long ni = n % p, ri = r % p;
    if (ri > ni) return 0;
    return nCr(ni, ri, p) * lucas(n / p, r / p, p) % p;
}
```

---

## 10. Stirling Numbers

### Stirling Numbers of the Second Kind S(n, k)

> Number of ways to partition n items into exactly k non-empty subsets.

```
S(n, k) = k × S(n-1, k) + S(n-1, k-1)
  → Either the nth item goes into one of k existing groups: k × S(n-1, k)
  → Or it forms its own new group: S(n-1, k-1)

Base: S(n, 0) = 0 (n≥1), S(0, 0) = 1, S(n, n) = 1

Explicit formula: S(n,k) = (1/k!) × Σ (-1)^j × C(k,j) × (k-j)^n
```

### Bell Numbers B(n)

> Number of ways to partition n items into any number of non-empty subsets.

```
B(n) = Σ S(n, k) for k = 0..n

B(0)=1, B(1)=1, B(2)=2, B(3)=5, B(4)=15, B(5)=52
```

---

## 11. Counting on Grids — Lattice Paths

```
Paths from (0,0) to (m,n) moving only right(→) and up(↑):
  Total steps = m + n (m right steps, n up steps)
  Answer = C(m+n, m) = C(m+n, n)

With obstacles: use inclusion-exclusion or DP

Paths BELOW the diagonal (Dyck paths):
  (0,0) to (n,n) never going above y=x
  Answer = Catalan number Cₙ = C(2n,n) / (n+1)

Reflection principle:
  Bad paths (0,0)→(m,n) touching y=x+1 
  = Total paths reflected at y=x+1
  = C(m+n, ...) - C(m+n, ...)  (count with reflection)
```

```cpp
// Grid paths from (0,0) to (r,c) with some cells blocked
// Use DP: dp[i][j] = number of paths to (i,j)
long long gridPaths(int r, int c, vector<vector<bool>>& blocked) {
    vector<vector<long long>> dp(r+1, vector<long long>(c+1, 0));
    dp[0][0] = blocked[0][0] ? 0 : 1;
    for (int i = 0; i <= r; i++)
        for (int j = 0; j <= c; j++) {
            if (blocked[i][j]) { dp[i][j] = 0; continue; }
            if (i > 0) dp[i][j] = (dp[i][j] + dp[i-1][j]) % MOD;
            if (j > 0) dp[i][j] = (dp[i][j] + dp[i][j-1]) % MOD;
        }
    return dp[r][c];
}
```

---

## 12. Power of a Prime in n! (Legendre's Formula)

```
The exponent of prime p in n! is:
  v_p(n!) = ⌊n/p⌋ + ⌊n/p²⌋ + ⌊n/p³⌋ + ...

Example: Power of 2 in 10!
  ⌊10/2⌋ + ⌊10/4⌋ + ⌊10/8⌋ = 5 + 2 + 1 = 8
  So 10! = 3628800 = 2⁸ × 14175

Application: Is C(n, r) divisible by p?
  v_p(C(n,r)) = v_p(n!) - v_p(r!) - v_p((n-r)!)
  This equals the number of carries when adding r and (n-r) in base p!
```

```cpp
// Power of prime p in n!
long long legendreFormula(long long n, long long p) {
    long long result = 0;
    long long pk = p;
    while (pk <= n) {
        result += n / pk;
        pk *= p;
    }
    return result;
}

// Number of trailing zeros in n! = power of 5 in n! (since 2s > 5s always)
long long trailingZeros(long long n) {
    return legendreFormula(n, 5);
}
```

---

## 13. Common CP Applications — Cheat Sheet

| Problem | Formula/Technique |
|---|---|
| Choose r from n | C(n, r) |
| Arrange r from n | P(n, r) = n!/(n-r)! |
| Distribute n balls into k boxes | Stars & Bars: C(n+k-1, k-1) |
| Grid paths (0,0)→(m,n) | C(m+n, m) |
| Valid parentheses with n pairs | Catalan: C(2n,n)/(n+1) |
| Number of BSTs with n nodes | Catalan: Cₙ |
| Subsets of size k | C(n, k) |
| All subsets | 2ⁿ |
| Multiset coefficient | C(n+k-1, k) |
| Derangements | D(n) = (n-1)(D(n-1)+D(n-2)) |
| Partition into k groups | Stirling S(n, k) |
| Necklaces/bracelets | Burnside's lemma |

---

## 14. Summary — Quick Reference

```
┌──────────────────────────────────────────────────────────────┐
│ FORMULA                    │ MEANING                         │
├──────────────────────────────────────────────────────────────┤
│ n!                         │ Permutations of n items         │
│ C(n,r) = n! / (r!(n-r)!)  │ Choose r from n                │
│ C(n+k-1, k-1)             │ Stars & Bars (non-neg)         │
│ C(2n,n) / (n+1)           │ nth Catalan number             │
│ n! × Σ(-1)^k/k!           │ Derangements                  │
│ Σ(-1)^k × C(k,...) × ...  │ Inclusion-Exclusion            │
│ ⌊n/p⌋ + ⌊n/p²⌋ + ...     │ Power of p in n!              │
│ Π C(nᵢ, rᵢ) mod p         │ Lucas' theorem                │
└──────────────────────────────────────────────────────────────┘
```

---

## Related Topics

- [Modular Arithmetic](./Modular_Arithmetic.md) — nCr mod p uses modular inverse
- [Prime Numbers & Sieve](./Prime_Numbers_Sieve.md) — Legendre's formula
- [Number Theory](./Number_Theory.md) — Euler's totient in Burnside's
- [Binary Exponentiation](./Binary_Exponentiation.md) — fast power for nCr computation
