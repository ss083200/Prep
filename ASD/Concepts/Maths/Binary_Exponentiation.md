# Binary Exponentiation & Matrix Exponentiation

> **Goal:** Master binary exponentiation (fast power) and its powerful extension — matrix exponentiation. These transform O(n) linear recurrence computations into O(log n), enabling solutions to problems with n up to 10¹⁸.

---

## 0. What Is This & Why Should You Care?

**What is Binary Exponentiation?**

Binary exponentiation (also called "exponentiation by squaring" or "fast power") is a technique to compute a^n in O(log n) multiplications instead of O(n). The idea: instead of multiplying `a` by itself `n` times one by one, you repeatedly SQUARE the base and use the binary representation of `n` to combine the right powers.

Think of it like this: to compute 3¹³, you don't multiply 3 thirteen times. Instead: 3¹³ = 3⁸ × 3⁴ × 3¹. You get 3⁸ by squaring three times (3→ 9→81→6561), and you only do 3 squarings + 2 multiplies = 5 operations instead of 12.

**Matrix Exponentiation** extends this to matrices: compute M^n for a k×k matrix in O(k³ log n). This is the magic trick that lets you solve linear recurrences (like Fibonacci) at index n = 10¹⁸.

**Why does this matter for CP/DSA?**

1. **Modular exponentiation:** Computing a^n mod m is needed CONSTANTLY — for modular inverses (a^(m-2) mod m), Fermat's theorem, RSA-style problems. You CANNOT compute a^(10⁹+5) by multiplying one by one.

2. **Linear recurrences at huge indices:** "What is the n-th Fibonacci number where n = 10¹⁸?" Normal DP is O(n) = way too slow. Matrix exponentiation gives O(log n).

3. **Graph problems:** "Count paths of length exactly K in a graph" = raise adjacency matrix to the K-th power.

4. **DP optimization:** When DP transitions are linear (fixed number of states, fixed transition coefficients), matrix exponentiation turns O(n) DP into O(log n).

**When will you use this?**

- **"Compute a^n mod m"** → Binary exponentiation (this is used in EVERY modular arithmetic problem)
- **"Find modular inverse of a"** → a^(m-2) mod m using fast power
- **"n-th term of linear recurrence with n up to 10¹⁸"** → Matrix exponentiation
- **"Count paths of length K in graph"** → Adjacency matrix raised to K
- **"Apply a permutation/transformation N times"** → Exponentiation of the operation
- **"Compute Fibonacci(10¹⁸) mod p"** → 2×2 matrix exponentiation
- **Any problem where N is absurdly large (10¹⁸) but the state space is small** → Matrix exp

**Key mental model:** Binary exponentiation works for ANY associative operation. If you can "square" something (apply it to itself) and the operation is associative, you can exponentiate it in O(log n). Multiplication, matrix multiplication, function composition, permutation composition — all qualify.

---

## 1. Binary Exponentiation — Core Idea

```
Problem: Compute a^n efficiently.

Naïve: multiply a, n times → O(n)  [TOO SLOW for n = 10¹⁸]

Key insight: use the binary representation of the exponent!
  a¹³ = a^(1101₂) = a⁸ × a⁴ × a¹

  We only need log₂(n) squarings + at most log₂(n) multiplications
  → O(log n) total!

Visualization:
  n = 13 = 1101₂

  Bit position:  3    2    1    0
  Bit value:     1    1    0    1
  Power:        a⁸   a⁴   -   a¹
  
  Result = a⁸ × a⁴ × a¹ = a¹³
```

```cpp
// Basic binary exponentiation: a^n
long long power(long long a, long long n) {
    long long result = 1;
    while (n > 0) {
        if (n & 1) result *= a;    // if bit is set, multiply into result
        a *= a;                     // square the base
        n >>= 1;                   // shift to next bit
    }
    return result;
}

// Modular binary exponentiation: a^n mod m
long long power(long long a, long long n, long long m) {
    long long result = 1;
    a %= m;                         // reduce base first
    while (n > 0) {
        if (n & 1) result = result * a % m;
        a = a * a % m;
        n >>= 1;
    }
    return result;
}
```

**Dry run: 3⁷ mod 11**
```
a=3, n=7=111₂, m=11, result=1

Step 1: n=111₂, bit=1 → result = 1×3 = 3
        a = 3×3 = 9,  n = 11₂

Step 2: n=11₂,  bit=1 → result = 3×9 = 27 → 27%11 = 5
        a = 9×9 = 81 → 81%11 = 4,  n = 1₂

Step 3: n=1₂,   bit=1 → result = 5×4 = 20 → 20%11 = 9
        a = 4×4 = 16 → 16%11 = 5,  n = 0

Answer: 3⁷ mod 11 = 9  ✓ (verify: 3⁷ = 2187, 2187 mod 11 = 9)
```

---

## 2. Applications of Binary Exponentiation

### Modular inverse (prime modulus)
```cpp
long long modInverse(long long a, long long p) {
    return power(a, p - 2, p);  // Fermat's little theorem
}
```

### Large Fibonacci mod m
```cpp
// Using matrix exponentiation (see Section 4 below)
```

### Exponentiation of any associative operation
```
Binary exponentiation works for ANY associative operation, not just multiplication!
  • Matrix multiplication → compute Aⁿ in O(k³ log n) for k×k matrix
  • String concatenation → repeat string 2ⁿ times efficiently  
  • Function composition → apply function n times in O(log n)
  • Permutation power → apply permutation n times
```

---

## 3. Matrix Multiplication Review

```
Matrix A (p×q) × Matrix B (q×r) = Matrix C (p×r)

C[i][j] = Σ A[i][k] × B[k][j]  for k = 0..q-1

┌       ┐   ┌       ┐   ┌                   ┐
│ 1  2  │ × │ 5  6  │ = │ 1×5+2×7  1×6+2×8 │ = │ 19  22 │
│ 3  4  │   │ 7  8  │   │ 3×5+4×7  3×6+4×8 │   │ 43  50 │
└       ┘   └       ┘   └                   ┘

Time: O(p × q × r)  →  O(k³) for k×k matrices
```

```cpp
typedef vector<vector<long long>> Matrix;

Matrix multiply(const Matrix& A, const Matrix& B, long long mod) {
    int n = A.size(), m = B[0].size(), k = B.size();
    Matrix C(n, vector<long long>(m, 0));
    for (int i = 0; i < n; i++)
        for (int j = 0; j < m; j++)
            for (int p = 0; p < k; p++)
                C[i][j] = (C[i][j] + A[i][p] * B[p][j]) % mod;
    return C;
}
```

---

## 4. Matrix Exponentiation — The Power Tool

> Compute Mⁿ for a k×k matrix M in O(k³ log n).

```cpp
Matrix matPow(Matrix M, long long n, long long mod) {
    int k = M.size();
    // Identity matrix
    Matrix result(k, vector<long long>(k, 0));
    for (int i = 0; i < k; i++) result[i][i] = 1;
    
    while (n > 0) {
        if (n & 1) result = multiply(result, M, mod);
        M = multiply(M, M, mod);
        n >>= 1;
    }
    return result;
}
```

---

## 5. Solving Linear Recurrences with Matrix Exponentiation

> **🔑 Key insight:** Any linear recurrence f(n) = c₁f(n-1) + c₂f(n-2) + ... + cₖf(n-k) can be solved in O(k³ log n) using matrix exponentiation.

### Example 1: Fibonacci

```
f(n) = f(n-1) + f(n-2)

Matrix form:
┌         ┐   ┌     ┐ⁿ   ┌      ┐
│ f(n)    │ = │ 1 1 │  × │ f(1) │
│ f(n-1)  │   │ 1 0 │    │ f(0) │
└         ┘   └     ┘    └      ┘

Why? One step:
  │ f(n)   │   │ 1 1 │   │ f(n-1) │   │ f(n-1)+f(n-2) │   │ f(n)   │
  │ f(n-1) │ = │ 1 0 │ × │ f(n-2) │ = │ f(n-1)        │ = │ f(n-1) │  ✓

So [f(n), f(n-1)]ᵀ = M^(n-1) × [f(1), f(0)]ᵀ
```

```cpp
// Fibonacci in O(log n) using matrix exponentiation
long long fibonacci(long long n, long long mod) {
    if (n <= 1) return n;
    Matrix M = {{1, 1}, {1, 0}};
    Matrix result = matPow(M, n - 1, mod);
    return result[0][0];  // result[0][0] * f(1) + result[0][1] * f(0)
}
```

### Example 2: Tribonacci (3-term recurrence)

```
f(n) = f(n-1) + f(n-2) + f(n-3)

Matrix form (3×3):
┌         ┐   ┌       ┐ⁿ   ┌      ┐
│ f(n)    │   │ 1 1 1 │    │ f(2) │
│ f(n-1)  │ = │ 1 0 0 │  × │ f(1) │
│ f(n-2)  │   │ 0 1 0 │    │ f(0) │
└         ┘   └       ┘    └      ┘
```

### Example 3: General k-term recurrence

```
f(n) = c₁f(n-1) + c₂f(n-2) + ... + cₖf(n-k)

Transformation matrix (k×k):
┌              ┐
│ c₁ c₂ c₃ ... cₖ │   ← recurrence coefficients
│ 1  0  0  ... 0   │
│ 0  1  0  ... 0   │   ← shift down (companion matrix)
│ ...              │
│ 0  0  ... 1  0   │
└              ┘

State vector: [f(n-1), f(n-2), ..., f(n-k)]ᵀ
```

### Example 4: Recurrence with constant term

```
f(n) = 2f(n-1) + 3  (non-homogeneous: has constant +3)

Trick: add a dummy variable that stays constant!

State: [f(n), 1]ᵀ
Matrix:
│ 2 3 │   │ f(n-1) │   │ 2f(n-1)+3 │   │ f(n) │
│ 0 1 │ × │   1    │ = │     1     │ = │  1   │  ✓
```

---

## 6. Classic Problems Solved by Matrix Exponentiation

### Number of paths of length n in a graph

```
If A is the adjacency matrix of a graph, then:
  A^n[i][j] = number of paths of length exactly n from vertex i to vertex j

This works because matrix multiplication naturally counts paths:
  paths of length 2 from i to j = Σ A[i][k] × A[k][j] (go through intermediate k)
```

```cpp
// Count paths of length n from src to dst in graph with k nodes
long long countPaths(Matrix& adj, int src, int dst, long long n, long long mod) {
    Matrix result = matPow(adj, n, mod);
    return result[src][dst];
}
```

### Counting tilings / DP state transitions

```
When a DP has a fixed number of states and transitions are linear:
  dp[i] = some linear combination of dp[i-1], dp[i-2], ...

You can express the transition as a matrix and use mat-exp to compute dp[n]!
This is the #1 trick for "compute dp[10¹⁸]" problems.
```

---

## 7. Exponentiation of Permutations

> Apply a permutation P exactly n times in O(k log n) for a permutation of size k.

```
Permutation P = [2, 0, 1]  (maps 0→2, 1→0, 2→1)

Apply twice: P² = [1, 2, 0]  (0→2→1, 1→0→2, 2→1→0)
Apply thrice: P³ = [0, 1, 2] = identity (cycle length 3!)

To compute P^n efficiently:
  - Decompose into cycles
  - Each element's position after n steps = cycle[pos_in_cycle + n] mod cycle_length
  - O(k) total (even better than binary exp for permutations!)
```

```cpp
// Apply permutation p exactly n times to array arr
vector<int> permPower(vector<int>& p, long long n, vector<int>& arr) {
    int k = p.size();
    vector<int> result(k);
    vector<bool> visited(k, false);
    
    for (int i = 0; i < k; i++) {
        if (visited[i]) continue;
        // Find the cycle containing i
        vector<int> cycle;
        int j = i;
        while (!visited[j]) {
            visited[j] = true;
            cycle.push_back(j);
            j = p[j];
        }
        int len = cycle.size();
        for (int idx = 0; idx < len; idx++)
            result[cycle[(idx + n) % len]] = arr[cycle[idx]];
    }
    return result;
}
```

---

## 8. Binary Lifting (Sparse Table for Ancestors)

> A related technique: precompute 2⁰, 2¹, 2², ... th ancestors to answer "kth ancestor" in O(log n).

```
up[v][j] = 2^j-th ancestor of node v

Precomputation: up[v][j] = up[up[v][j-1]][j-1]
  (the 2^j-th ancestor = 2^(j-1)-th ancestor of the 2^(j-1)-th ancestor)

Query kth ancestor:
  Decompose k in binary, jump through set bits
  
This is binary exponentiation applied to "following parent pointers"!
```

```cpp
// Binary lifting for kth ancestor
const int LOG = 20;  // supports up to 2^20 = 10^6 depth
int up[MAXN][LOG];

void preprocess(int n, vector<int>& parent) {
    for (int v = 0; v < n; v++) up[v][0] = parent[v];
    for (int j = 1; j < LOG; j++)
        for (int v = 0; v < n; v++)
            up[v][j] = (up[v][j-1] == -1) ? -1 : up[up[v][j-1]][j-1];
}

int kthAncestor(int v, int k) {
    for (int j = 0; j < LOG && v != -1; j++)
        if (k & (1 << j)) v = up[v][j];
    return v;
}
```

---

## 9. Summary of Complexity

```
┌──────────────────────────────────────────────────────────────────┐
│ TECHNIQUE                    │ TIME              │ WHEN TO USE    │
├──────────────────────────────────────────────────────────────────┤
│ Binary exponentiation        │ O(log n)          │ a^n mod m      │
│ Matrix exponentiation (k×k)  │ O(k³ log n)       │ Linear recur.  │
│ Permutation power            │ O(k)              │ Apply perm n×  │
│ Binary lifting               │ O(n log n) pre    │ Kth ancestor   │
│                              │ O(log n) query    │ LCA            │
│ Exponentiation by squaring   │ O(T(op) × log n)  │ Any assoc. op  │
└──────────────────────────────────────────────────────────────────┘

Key: Binary exponentiation works for ANY associative operation!
  • Numbers (multiplication)
  • Matrices (multiplication)
  • Polynomials (multiplication)
  • Permutations (composition)
  • Functions (composition)
  • Strings (concatenation, for building repeated patterns)
```

---

## 10. Common Patterns in CP

| Problem | Approach |
|---|---|
| a^n mod m | Standard binary exp |
| Fibonacci(10¹⁸) mod m | 2×2 matrix exp |
| k-term linear recurrence at n=10¹⁸ | k×k matrix exp |
| Paths of length n in graph | Adjacency matrix^n |
| DP with fixed states, n=10¹⁸ | Transition matrix^n |
| Apply permutation n times | Cycle decomposition |
| kth ancestor in tree | Binary lifting |
| LCA queries | Binary lifting |
| Repeated doubling | Same core idea |

---

## Related Topics

- [Modular Arithmetic](./Modular_Arithmetic.md) — mod during exponentiation
- [Number Theory](./Number_Theory.md) — Euler's theorem reduces exponent
- [Combinatorics](./Combinatorics.md) — uses fast power for nCr
- [Matrix Exponentiation (Advanced)](./Matrix_Exponentiation.md) — more complex examples
