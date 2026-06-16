# Number Theory — GCD, LCM & Euclidean Algorithm

> **Goal:** Master the foundational number theory concepts that underpin countless DSA/CP problems: GCD, LCM, the Euclidean algorithm, and the Extended Euclidean algorithm. These are building blocks for modular arithmetic, Diophantine equations, and more.

---

## 0. What Is This & Why Should You Care?

**What is Number Theory?**

Number theory is the branch of mathematics that studies properties and relationships of integers — divisibility, factors, primes, remainders, and how numbers relate to each other structurally. In the context of DSA/CP, it's the toolkit you reach for whenever a problem involves integers and their properties rather than data structures.

**Why does this matter for CP/DSA?**

Almost every competitive programming contest has at least one problem that requires number theory. If a problem says "find the largest X that divides both A and B", "reduce a fraction", "determine if you can reach position X from Y", or "find the modular inverse" — you need these concepts. Number theory is also the *foundation* for modular arithmetic, which is required in nearly every counting/DP problem that asks for "answer mod 10⁹+7".

**When will you use this?**

- **GCD/LCM:** Any problem involving fractions (reduce to lowest terms), step sizes ("can robot reach position X moving in steps of A or B?"), cycle synchronization ("when do two events align?"), array problems ("make all elements equal")
- **Extended GCD:** Computing modular inverses, solving equations like "find x, y such that ax + by = c" (e.g., moving on a grid with fixed jump sizes)
- **Euler's Totient:** Counting numbers coprime to N, problems involving reduced fractions, RSA-style modular exponent reduction
- **Diophantine Equations:** "Can this equation be satisfied with integer values?" — classic in reachability, coin change variants, and number puzzles

**Real problem examples:**
- "Given array, find GCD of all pairwise absolute differences" → GCD of array
- "Reduce fraction a/b to lowest terms" → divide by GCD
- "Water jug problem: can you measure exactly Z liters with jugs of A and B?" → Z must be divisible by GCD(A, B)
- "Find x such that ax ≡ 1 (mod m)" → Extended GCD

---

## 1. Divisibility Basics

```
a divides b (written a | b) means:
  b = a × k  for some integer k

Example: 3 | 12  because 12 = 3 × 4
         5 ∤ 12  because 12/5 is not an integer

Key properties:
  • If a | b and a | c, then a | (b ± c)
  • If a | b and a | c, then a | (b × c)
  • If a | b and b | c, then a | c  (transitivity)
  • If a | b, then a | (b × k) for any integer k
```

---

## 2. GCD (Greatest Common Divisor)

```
GCD(a, b) = largest positive integer that divides both a and b

Example: GCD(12, 18)
  Divisors of 12: {1, 2, 3, 4, 6, 12}
  Divisors of 18: {1, 2, 3, 6, 9, 18}
  Common: {1, 2, 3, 6}
  GCD = 6

Special cases:
  GCD(a, 0) = a        ← base case (crucial!)
  GCD(0, 0) = 0        ← by convention
  GCD(a, a) = a
  GCD(a, 1) = 1
```

### Euclidean Algorithm — The Fast Way

> **🔑 Key insight:** `GCD(a, b) = GCD(b, a % b)` — the remainder preserves the GCD.

**Why it works:**
```
If d divides both a and b, then d also divides (a - b), (a - 2b), ..., (a mod b).
So every common divisor of (a, b) is also a common divisor of (b, a mod b).
The converse is also true → they have the SAME set of common divisors → same GCD.
```

**Visual trace:**
```
GCD(252, 105):
  252 = 2 × 105 + 42    → GCD(252, 105) = GCD(105, 42)
  105 = 2 × 42  + 21    → GCD(105, 42)  = GCD(42, 21)
   42 = 2 × 21  + 0     → GCD(42, 21)   = GCD(21, 0) = 21  ✓

Each step: bigger number gets REPLACED by remainder
         → numbers shrink rapidly (at least halved every 2 steps)
```

```cpp
// Iterative (preferred — no stack overflow)
int gcd(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

// Recursive (elegant, same logic)
int gcd(int a, int b) {
    if (b == 0) return a;
    return gcd(b, a % b);
}

// C++17: std::__gcd(a, b) or std::gcd(a, b) in <numeric>
```

**Time Complexity:** O(log(min(a, b))) — at most ~log₂(min(a,b)) × 2 steps.

> **Why O(log)?** After two steps, `a` is reduced to at most half its value. Worst case: consecutive Fibonacci numbers (e.g., GCD(F_n, F_{n-1}) takes exactly n steps).

---

## 3. LCM (Least Common Multiple)

```
LCM(a, b) = smallest positive integer divisible by both a and b

Fundamental relationship:
  ┌───────────────────────────────────────────┐
  │  LCM(a, b) = (a × b) / GCD(a, b)        │
  │                                           │
  │  Or, to avoid overflow:                   │
  │  LCM(a, b) = (a / GCD(a, b)) × b        │
  └───────────────────────────────────────────┘

Example: LCM(12, 18) = (12 × 18) / GCD(12, 18) = 216 / 6 = 36
  Verify: 36 / 12 = 3 ✓,  36 / 18 = 2 ✓
```

```cpp
long long lcm(long long a, long long b) {
    return a / __gcd(a, b) * b;  // divide first to prevent overflow
}
```

### GCD/LCM of Multiple Numbers

```cpp
// GCD of array: fold pairwise
int gcdArray(vector<int>& arr) {
    int result = arr[0];
    for (int i = 1; i < arr.size(); i++)
        result = __gcd(result, arr[i]);
    return result;
}

// LCM of array
long long lcmArray(vector<int>& arr) {
    long long result = arr[0];
    for (int i = 1; i < arr.size(); i++)
        result = result / __gcd(result, (long long)arr[i]) * arr[i];
    return result;
}
```

---

## 4. Extended Euclidean Algorithm

> Finds integers x, y such that: **ax + by = GCD(a, b)** (Bézout's identity)

This is essential for computing **modular inverses**.

```
Bézout's Identity:
  For any integers a, b (not both 0), there exist integers x, y such that:
    ax + by = GCD(a, b)

Example: GCD(30, 12) = 6
  30 × 1 + 12 × (-2) = 30 - 24 = 6  ✓
  So x = 1, y = -2
```

### How Extended GCD Works

```
We trace back through the Euclidean algorithm:

GCD(30, 12):
  30 = 2 × 12 + 6
  12 = 2 × 6  + 0    → GCD = 6

Now work backwards:
  6 = 30 - 2 × 12           → x=1, y=-2
  
More complex example — GCD(161, 28):
  161 = 5 × 28 + 21
   28 = 1 × 21 + 7
   21 = 3 × 7  + 0    → GCD = 7
   
  Back-substitute:
  7 = 28 - 1 × 21
    = 28 - 1 × (161 - 5 × 28)
    = 6 × 28 - 1 × 161
    
  So: 161 × (-1) + 28 × 6 = 7  ✓
```

```cpp
// Returns GCD, sets x and y such that a*x + b*y = gcd(a,b)
int extGcd(int a, int b, int &x, int &y) {
    if (b == 0) {
        x = 1;     // a*1 + 0*0 = a = gcd(a, 0)
        y = 0;
        return a;
    }
    int x1, y1;
    int g = extGcd(b, a % b, x1, y1);
    // From: b*x1 + (a%b)*y1 = g
    // Since a%b = a - (a/b)*b:
    //   b*x1 + (a - (a/b)*b)*y1 = g
    //   a*y1 + b*(x1 - (a/b)*y1) = g
    x = y1;
    y = x1 - (a / b) * y1;
    return g;
}
```

---

## 5. Key Properties & Identities

```
┌───────────────────────────────────────────────────────────┐
│ Property                           │ Formula              │
├───────────────────────────────────────────────────────────┤
│ Commutativity                      │ GCD(a,b) = GCD(b,a) │
│ Associativity                      │ GCD(a,b,c) = GCD(GCD(a,b), c) │
│ GCD × LCM = product               │ GCD(a,b) × LCM(a,b) = a × b  │
│ Coprime (relatively prime)         │ GCD(a,b) = 1        │
│ Linear combination                 │ GCD(a,b) | (ax + by) for all x,y │
│ GCD with remainder                 │ GCD(a,b) = GCD(b, a mod b) │
│ Scale property                     │ GCD(ka, kb) = k × GCD(a,b)  │
│ Distributive over LCM              │ GCD(a, LCM(b,c)) = LCM(GCD(a,b), GCD(a,c)) │
└───────────────────────────────────────────────────────────┘
```

---

## 6. Prime Factorization View of GCD/LCM

```
Every integer n > 1 has a unique prime factorization:
  n = p₁^a₁ × p₂^a₂ × ... × pₖ^aₖ

Example:
  12 = 2² × 3¹
  18 = 2¹ × 3²

GCD takes MIN of each prime's exponent:
  GCD(12, 18) = 2^min(2,1) × 3^min(1,2) = 2¹ × 3¹ = 6

LCM takes MAX of each prime's exponent:
  LCM(12, 18) = 2^max(2,1) × 3^max(1,2) = 2² × 3² = 36

This is WHY: GCD × LCM = a × b
  min(a,b) + max(a,b) = a + b  (for each prime's exponent)
```

---

## 7. Linear Diophantine Equations

> Solve: **ax + by = c** for integers x, y.

```
Theorem:
  ax + by = c has integer solutions ⟺ GCD(a, b) | c

If GCD(a,b) = g and g | c:
  1. Use Extended GCD to find x₀, y₀ such that ax₀ + by₀ = g
  2. Multiply: x₀' = x₀ × (c/g), y₀' = y₀ × (c/g)
     → a × x₀' + b × y₀' = c  (one particular solution)
  3. General solution:
     x = x₀' + (b/g) × t
     y = y₀' - (a/g) × t    for any integer t
```

```cpp
// Find one solution to ax + by = c (returns false if no solution)
bool solveDiophantine(long long a, long long b, long long c,
                      long long &x, long long &y) {
    int g = extGcd(abs(a), abs(b), x, y);
    if (c % g != 0) return false;  // no solution
    
    x *= c / g;
    y *= c / g;
    if (a < 0) x = -x;
    if (b < 0) y = -y;
    return true;
}
```

---

## 8. Common CP/Interview Applications

| Problem Type | Technique Used |
|---|---|
| "Can you reach state X from state Y in steps of a,b?" | Check if GCD(a,b) divides distance |
| "Minimum operations to make array elements equal" | GCD of all pairwise differences |
| "Reduce fraction a/b" | Divide both by GCD(a,b) |
| "Find modular inverse of a mod m" | Extended GCD (when GCD(a,m)=1) |
| "Chicken McNugget / Frobenius" | Largest un-representable = ab - a - b (when GCD(a,b)=1) |
| "LCM of array for cycle detection" | Fold pairwise LCM |
| "Steps to synchronize two periodic events" | LCM of periods |

---

## 9. Euler's Totient Function φ(n)

> **φ(n)** = count of integers in [1, n] that are coprime to n (GCD with n is 1).

```
Examples:
  φ(1) = 1     {1}
  φ(6) = 2     {1, 5}           (2,3,4,6 share factors with 6)
  φ(7) = 6     {1,2,3,4,5,6}   (prime → all smaller numbers coprime)
  φ(12) = 4    {1, 5, 7, 11}

Formula using prime factorization n = p₁^a₁ × p₂^a₂ × ...:
  φ(n) = n × (1 - 1/p₁) × (1 - 1/p₂) × ... × (1 - 1/pₖ)

Example: φ(12) = 12 × (1 - 1/2) × (1 - 1/3) = 12 × 1/2 × 2/3 = 4

Key properties:
  • φ(p) = p - 1  for prime p
  • φ(p^k) = p^k - p^(k-1) = p^(k-1) × (p-1)
  • φ(a×b) = φ(a) × φ(b)  when GCD(a,b) = 1 (multiplicative)
  • Σ φ(d) for all d|n = n  (divisors sum property)
```

```cpp
// Compute φ(n) in O(√n)
int eulerTotient(int n) {
    int result = n;
    for (int p = 2; p * p <= n; p++) {
        if (n % p == 0) {
            while (n % p == 0) n /= p;
            result -= result / p;  // result *= (1 - 1/p)
        }
    }
    if (n > 1) result -= result / n;  // remaining prime factor
    return result;
}

// Sieve-based: compute φ for all numbers 1..N in O(N log log N)
vector<int> phiSieve(int N) {
    vector<int> phi(N + 1);
    iota(phi.begin(), phi.end(), 0);  // phi[i] = i initially
    for (int p = 2; p <= N; p++) {
        if (phi[p] == p) {  // p is prime
            for (int j = p; j <= N; j += p)
                phi[j] -= phi[j] / p;
        }
    }
    return phi;
}
```

---

## 10. Euler's Theorem & Fermat's Little Theorem

```
┌─────────────────────────────────────────────────────────────┐
│ EULER'S THEOREM:                                             │
│   If GCD(a, n) = 1, then:  a^φ(n) ≡ 1 (mod n)            │
│                                                              │
│ FERMAT'S LITTLE THEOREM (special case for prime p):         │
│   If p is prime and p ∤ a, then:  a^(p-1) ≡ 1 (mod p)    │
│                                                              │
│   Corollary: a^(-1) ≡ a^(p-2) (mod p)                     │
│   → This gives us MODULAR INVERSE for prime moduli!        │
└─────────────────────────────────────────────────────────────┘
```

This connects directly to modular arithmetic — see `Modular_Arithmetic.md` for details.

---

## 11. Summary — Quick Reference

```
┌──────────────────────────────────────────────────────────────┐
│ OPERATION         │ CODE / FORMULA           │ COMPLEXITY    │
├──────────────────────────────────────────────────────────────┤
│ GCD(a, b)         │ gcd(b, a%b), base: b=0  │ O(log min)   │
│ LCM(a, b)         │ a / gcd(a,b) * b        │ O(log min)   │
│ Extended GCD      │ ax + by = gcd(a,b)      │ O(log min)   │
│ Euler's Totient   │ n × Π(1 - 1/p)         │ O(√n)        │
│ Totient Sieve     │ similar to prime sieve   │ O(N log logN)│
│ Diophantine check │ gcd(a,b) | c ?          │ O(log min)   │
└──────────────────────────────────────────────────────────────┘
```

---

## Related Topics

- [Modular Arithmetic](./Modular_Arithmetic.md) — mod inverse uses Extended GCD
- [Prime Numbers & Sieve](./Prime_Numbers_Sieve.md) — prime factorization for GCD/LCM
- [Binary Exponentiation](./Binary_Exponentiation.md) — fast a^(p-2) for mod inverse
- [Combinatorics](./Combinatorics.md) — nCr mod p uses Fermat's theorem
