# Permutations & Combinations — Problem-Solving Guide

> **Goal:** Master every type of permutation and combination problem that appears in CP and interviews. This is the practical problem-solving companion — knowing WHICH formula to use WHEN, handling constraints like repetition, restrictions, and circular arrangements.

---

## 0. What Is This & Why Should You Care?

**What are Permutations & Combinations?**

At their core, these answer two fundamental questions:
- **Permutation:** "In how many ways can I ARRANGE things?" (order matters: ABC ≠ BAC)
- **Combination:** "In how many ways can I SELECT things?" (order doesn't matter: ABC = BAC = CBA)

Think of it this way: if you're picking 3 people for a photo lineup (who stands where matters), that's a permutation. If you're picking 3 people for a team (just who's on it matters), that's a combination.

**Why does this matter for CP/DSA?**

This is the BREAD AND BUTTER of counting problems. You cannot solve counting problems in CP without fluency in P&C. The difference between getting a counting problem right vs. wrong is often recognizing:
- Does order matter here? (Permutation vs. Combination)
- Can items repeat? (With vs. without repetition)
- Are there constraints? (Direct counting vs. complement)

Many problems that look hard are actually just one of these standard types in disguise. Once you recognize the type, the formula is immediate.

**When will you use this?**

- **Passwords/codes:** "How many 4-digit PINs with no repeated digits?" → P(10,4)
- **Teams/committees:** "Choose 5 from 20 people" → C(20,5)
- **Anagrams:** "How many distinct arrangements of MISSISSIPPI?" → Multinomial
- **Seating arrangements:** "People around a round table" → Circular permutation
- **At-least/at-most constraints:** "At least 2 women in committee of 5" → Casework or complement
- **Distribution:** "Give n candies to k children" → Stars & Bars
- **Ranking:** "What's the rank of this permutation in sorted order?" → Factoradic / counting smaller
- **Generating next permutation:** Classic interview problem (LC #31)

**Relationship to Combinatorics.md:** This file is the PRACTICAL PROBLEM-SOLVING GUIDE with all formula types and recognition patterns. The Combinatorics file covers the theoretical foundations (Catalan, inclusion-exclusion, Stirling numbers, etc.) in more depth.

---

## 1. Decision Framework — Which Formula?

```
┌──────────────────────────────────────────────────────────────────┐
│ ASK YOURSELF:                                                     │
│                                                                   │
│ 1. Does ORDER matter?                                            │
│    YES → Permutation (arrangements)                              │
│    NO  → Combination (selections)                                │
│                                                                   │
│ 2. Is REPETITION allowed?                                        │
│    YES → "with repetition" formula                               │
│    NO  → standard formula                                        │
│                                                                   │
│ 3. Are items IDENTICAL or DISTINCT?                              │
│    Identical → divide by repetitions                             │
│    Distinct  → standard                                          │
│                                                                   │
│ 4. Are there RESTRICTIONS?                                       │
│    → Use complement counting or direct constraint handling       │
└──────────────────────────────────────────────────────────────────┘
```

---

## 2. The Four Core Cases

```
┌───────────────────────────────────────────────────────────────┐
│                    │ WITHOUT repetition │ WITH repetition      │
│────────────────────│────────────────────│──────────────────────│
│ ORDER matters      │  P(n,r) = n!/(n-r)!│  nʳ                 │
│ (Permutation)      │                    │                      │
│────────────────────│────────────────────│──────────────────────│
│ ORDER doesn't      │  C(n,r) = n!      │  C(n+r-1, r)        │
│ matter (Combo)     │        r!(n-r)!    │  (Stars & Bars)     │
└───────────────────────────────────────────────────────────────┘

Examples with 5 items {A, B, C, D, E}, choose 3:

Perm without rep: P(5,3) = 5×4×3 = 60     (ABC ≠ BAC)
Perm with rep:    5³ = 125                  (AAA allowed, ABC ≠ BAC)
Combo without rep: C(5,3) = 10             (ABC = BAC = CBA)
Combo with rep:   C(5+3-1, 3) = C(7,3) = 35  (AAA allowed, ABC = BAC)
```

---

## 3. Permutations — All Types

### Type 1: Arrange r items from n distinct items

```
P(n, r) = n × (n-1) × (n-2) × ... × (n-r+1) = n! / (n-r)!

Example: How many 3-letter "words" from {A,B,C,D,E}?
  P(5,3) = 5 × 4 × 3 = 60
  
Think: 5 choices for 1st, 4 for 2nd, 3 for 3rd = 60
```

### Type 2: Permutations with identical items

```
n items where item₁ repeats r₁ times, item₂ repeats r₂ times, ...

Arrangements = n! / (r₁! × r₂! × ... × rₖ!)

Example: "BANANA" = 6 letters (A:3, N:2, B:1)
  Arrangements = 6! / (3! × 2! × 1!) = 720 / 12 = 60

Example: "MISSISSIPPI" = 11 letters (I:4, S:4, P:2, M:1)
  Arrangements = 11! / (4! × 4! × 2! × 1!) = 34,650
```

### Type 3: Circular permutations

```
Arrange n items in a CIRCLE:
  (n-1)!  (fix one item to remove rotational equivalence)

Example: Seat 5 people around a round table:
  (5-1)! = 4! = 24

If REFLECTIONS are also same (necklace/bracelet):
  (n-1)! / 2

Example: 5 beads on a necklace (can flip):
  (5-1)! / 2 = 24 / 2 = 12
```

### Type 4: Permutations with restrictions

```
Case A: Certain items must be TOGETHER
  → Treat them as a single "super-item"
  → Arrange the group internally × arrange with other items

Example: 7 people, A and B must sit together:
  Treat AB as one unit → arrange 6 units: 6!
  A and B can swap within unit: × 2!
  Total = 6! × 2! = 1440

Case B: Certain items must NOT be together
  → Total - (together arrangements) = complement

Example: 7 people, A and B must NOT sit together:
  Total = 7! = 5040
  Together = 6! × 2! = 1440
  Answer = 5040 - 1440 = 3600

Case C: Items in SPECIFIC positions
  → Fix those items, arrange the rest

Example: 5 people in a row, A must be at an end:
  A at left end: 4! arrangements for others = 24
  A at right end: 4! = 24
  Total = 48
```

### Type 5: Derangements (no item in original position)

```
D(n) = n! × [1 - 1/1! + 1/2! - 1/3! + ... + (-1)ⁿ/n!]
D(n) = (n-1) × (D(n-1) + D(n-2))

D(1)=0, D(2)=1, D(3)=2, D(4)=9, D(5)=44, D(6)=265

Example: 4 letters in 4 wrong envelopes:
  D(4) = 4! × (1 - 1 + 1/2 - 1/6 + 1/24) = 24 × 3/8 = 9
```

```cpp
vector<long long> derangements(int n, long long mod) {
    vector<long long> D(n + 1);
    D[0] = 1; D[1] = 0;
    for (int i = 2; i <= n; i++)
        D[i] = (i - 1) * ((D[i-1] + D[i-2]) % mod) % mod;
    return D;
}
```

---

## 4. Combinations — All Types

### Type 1: Choose r from n distinct items

```
C(n, r) = n! / (r! × (n-r)!)

Example: Choose a committee of 3 from 10 people: C(10,3) = 120
```

### Type 2: Combinations with repetition (Multiset coefficient)

```
Choose r items from n types (can repeat): C(n+r-1, r)

Example: Buy 5 fruits from {apple, banana, cherry}:
  C(3+5-1, 5) = C(7, 5) = 21

This is Stars & Bars: distribute r identical balls into n distinct boxes.
```

### Type 3: Combinations with restrictions

```
Case A: Certain items MUST be included
  → Select them first, then choose remaining from the rest
  
  Example: Committee of 5 from 12, must include A and B:
  Fix A, B → choose 3 more from remaining 10: C(10, 3) = 120

Case B: Certain items must be EXCLUDED
  → Remove them from pool, choose from the rest
  
  Example: Committee of 5 from 12, A and B cannot be on it:
  Choose 5 from 10 remaining: C(10, 5) = 252

Case C: AT LEAST / AT MOST constraints
  → Sum over valid values, OR use complement

  Example: Choose 3+ women from 6 women and 4 men, committee of 5:
  3W+2M: C(6,3)×C(4,2) = 20×6 = 120
  4W+1M: C(6,4)×C(4,1) = 15×4 = 60
  5W+0M: C(6,5)×C(4,0) = 6×1 = 6
  Total = 186
```

### Type 4: Distribution problems

```
┌────────────────────────────────────────────────────────────────┐
│ BALLS    │ BOXES    │ FORMULA                                  │
├──────────┼──────────┼────────────────────────────────────────────│
│ Distinct │ Distinct │ kⁿ (each ball has k choices)             │
│ Distinct │ Identical│ Stirling S(n,1)+S(n,2)+...+S(n,k)       │
│ Identical│ Distinct │ C(n+k-1, k-1) (Stars & Bars)            │
│ Identical│ Identical│ Partitions of n into ≤ k parts           │
└────────────────────────────────────────────────────────────────┘

With minimum constraints (each box has ≥ 1):
│ Distinct │ Distinct │ k! × S(n, k) (surjections)             │
│ Identical│ Distinct │ C(n-1, k-1) (positive Stars & Bars)     │
```

---

## 5. Counting with Forbidden Patterns

### Inclusion-Exclusion Template

```
"How many permutations of {1..n} avoid positions P₁, P₂, ...?"

|good| = |total| - |bad₁ ∪ bad₂ ∪ ...|
       = |total| - (Σ|badᵢ| - Σ|badᵢ ∩ badⱼ| + ...)
```

### Subfactorial / Partial Derangements

```
How many permutations of n have EXACTLY k fixed points?
  C(n, k) × D(n-k)
  
  Choose which k are fixed: C(n,k)
  Derange the remaining n-k: D(n-k)
```

---

## 6. Multinomial Coefficients

```
Multinomial: distribute n distinct items into k groups of sizes r₁, r₂, ..., rₖ
  where r₁ + r₂ + ... + rₖ = n

  n! / (r₁! × r₂! × ... × rₖ!)

Example: Split 12 people into groups of 4, 4, 4:
  If groups are LABELED (Team A, B, C): 12! / (4!×4!×4!) = 34,650
  If groups are UNLABELED (identical): 12! / (4!×4!×4!×3!) = 5,775
    (divide by 3! because the 3 groups are interchangeable)
```

---

## 7. Generating Permutations & Combinations (Code)

### Next Permutation (lexicographic)

```cpp
// Generate next permutation in-place (STL-like)
bool nextPermutation(vector<int>& a) {
    int n = a.size(), i = n - 2;
    while (i >= 0 && a[i] >= a[i+1]) i--;  // find rightmost ascent
    if (i < 0) return false;                 // last permutation
    int j = n - 1;
    while (a[j] <= a[i]) j--;               // find rightmost larger
    swap(a[i], a[j]);                        // swap
    reverse(a.begin() + i + 1, a.end());     // reverse suffix
    return true;
}
// Or just: next_permutation(a.begin(), a.end());
```

### Generate all subsets of size k

```cpp
// Generate all C(n,k) combinations using bitmask
void generateCombinations(int n, int k) {
    // Gosper's hack: enumerate all bitmasks with exactly k bits set
    int mask = (1 << k) - 1;
    while (mask < (1 << n)) {
        // Process current combination (bits set = selected items)
        processMask(mask);
        
        // Get next mask with same number of bits
        int c = mask & (-mask);
        int r = mask + c;
        mask = (((r ^ mask) >> 2) / c) | r;
    }
}
```

### kth Permutation (without generating all)

```cpp
// Find the k-th permutation (0-indexed) of n elements
vector<int> kthPermutation(int n, long long k) {
    vector<int> result;
    vector<int> available;
    vector<long long> fact(n + 1, 1);
    
    for (int i = 1; i <= n; i++) fact[i] = fact[i-1] * i;
    for (int i = 1; i <= n; i++) available.push_back(i);
    
    for (int i = n; i >= 1; i--) {
        int idx = k / fact[i - 1];    // which block?
        k %= fact[i - 1];             // remainder within block
        result.push_back(available[idx]);
        available.erase(available.begin() + idx);
    }
    return result;
}
```

### Rank of a Permutation

```cpp
// Find the rank (0-indexed) of a given permutation among all perms of {1..n}
long long permutationRank(vector<int>& perm) {
    int n = perm.size();
    long long rank = 0;
    vector<long long> fact(n + 1, 1);
    for (int i = 1; i <= n; i++) fact[i] = fact[i-1] * i;
    
    for (int i = 0; i < n; i++) {
        // Count elements smaller than perm[i] that haven't been used
        int smaller = 0;
        for (int j = i + 1; j < n; j++)
            if (perm[j] < perm[i]) smaller++;
        rank += smaller * fact[n - 1 - i];
    }
    return rank;
}
```

---

## 8. Counting Tricks for CP

### Complement Counting
```
Count(valid) = Count(total) - Count(invalid)

ALWAYS consider this! Often "at least one" or "not all" is easier via complement.
  "At least 1 red" = Total - "no red" = C(n,k) - C(n-red, k)
```

### Double Counting / Bijection
```
If you can count the same thing in two different ways, set them equal.
Find a bijection between your problem and a known formula.

Example: Handshake lemma
  Σ degree(v) = 2 × |edges|
  (count each edge from both endpoints)
```

### Contribution Technique
```
Instead of counting "per arrangement", count "per item's contribution."

Example: Sum of all C(n,r) subsets' sums:
  Each element appears in C(n-1, r-1) subsets
  Answer = (sum of all elements) × C(n-1, r-1)
```

### Breaking by Position / Casework
```
When direct counting is hard, fix one variable and sum over cases.

Example: Permutations where first element > last element:
  By symmetry = exactly half of all permutations = n!/2
```

---

## 9. Common CP Problem Patterns

| Problem | Approach |
|---|---|
| Count sequences of length k from alphabet n | nᵏ |
| Count binary strings of length n with k ones | C(n, k) |
| Count paths in grid (0,0)→(m,n), only right/down | C(m+n, m) |
| Count non-decreasing sequences of length k, values 1..n | C(n+k-1, k) |
| Count anagrams of a word | n! / (r₁!×r₂!×...×rₖ!) |
| Ways to split n items into groups | Multinomial |
| Permutations avoiding a pattern | Catalan, DP |
| Circular arrangements of n people | (n-1)! |
| Count surjections (onto functions) | Inclusion-exclusion |
| Count strings with at least one of each char | Inclusion-exclusion |

---

## 10. Code Template — nCr mod p (Complete)

```cpp
const int MOD = 1e9 + 7;
const int MAXN = 2e6 + 5;

long long fact[MAXN], inv_fact[MAXN];

long long power(long long base, long long exp, long long mod) {
    long long res = 1;
    base %= mod;
    while (exp > 0) {
        if (exp & 1) res = res * base % mod;
        base = base * base % mod;
        exp >>= 1;
    }
    return res;
}

void precompute() {
    fact[0] = 1;
    for (int i = 1; i < MAXN; i++)
        fact[i] = fact[i-1] * i % MOD;
    inv_fact[MAXN-1] = power(fact[MAXN-1], MOD - 2, MOD);
    for (int i = MAXN-2; i >= 0; i--)
        inv_fact[i] = inv_fact[i+1] * (i+1) % MOD;
}

long long nCr(int n, int r) {
    if (r < 0 || r > n) return 0;
    return fact[n] % MOD * inv_fact[r] % MOD * inv_fact[n-r] % MOD;
}

long long nPr(int n, int r) {
    if (r < 0 || r > n) return 0;
    return fact[n] % MOD * inv_fact[n-r] % MOD;
}
```

---

## Related Topics

- [Combinatorics](./Combinatorics.md) — Catalan, Stars & Bars, Inclusion-Exclusion in depth
- [Modular Arithmetic](./Modular_Arithmetic.md) — computing nCr mod prime
- [Number Theory](./Number_Theory.md) — Euler's totient for counting coprimes
