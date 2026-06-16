# FFT & NTT (Fast Fourier Transform / Number Theoretic Transform)

> **When to use:** Multiply two polynomials (or convolve two sequences) in O(N log N) instead of O(N²). Essential for: string matching with wildcards, large number multiplication, counting problems reducible to convolution.

---

## 1. The Problem: Polynomial Multiplication

Given polynomials A(x) = a₀ + a₁x + a₂x² and B(x) = b₀ + b₁x + b₂x², compute C = A × B.

```
A = [1, 2, 3]  (= 1 + 2x + 3x²)
B = [4, 5]     (= 4 + 5x)
C = A × B = [4, 13, 22, 15]  (= 4 + 13x + 22x² + 15x³)

Naive: c[k] = Σ a[i] × b[k-i]  → O(N²)
FFT:   O(N log N)
```

```
╔══════════════════════════════════════════════════════════════════╗
║  THE KEY INSIGHT (evaluation-multiplication-interpolation):     ║
║                                                                  ║
║  1. EVALUATE A and B at N special points → O(N log N) via FFT ║
║  2. MULTIPLY pointwise: C(xᵢ) = A(xᵢ) × B(xᵢ) → O(N)       ║
║  3. INTERPOLATE C from its values → O(N log N) via inverse FFT ║
║                                                                  ║
║  The "special points" are the N-th roots of unity!              ║
║  (They have magical cancellation properties that make the       ║
║  evaluation matrix invertible and computable in O(N log N))     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. Roots of Unity — The Magic Points

The N-th roots of unity are N points equally spaced on the unit circle:

```
ωₙ = e^(2πi/N) = cos(2π/N) + i·sin(2π/N)

The N roots: ω⁰, ω¹, ω², ..., ωᴺ⁻¹

For N=8:
          Im
          |   ω¹
    ω²    |  /
      \   | /
       \  |/
  ω³────·+·────ω⁰ = 1    Re
       /  |\
      /   | \
    ω⁴    |  ω⁷
          ω⁵  ω⁶

KEY PROPERTIES:
  ωᴺ = 1  (they're N-th roots of 1)
  ω^(N/2) = -1  
  Sum of all roots = 0  (cancellation!)
  ω²ₙ = ωₙ/₂  (squaring roots of unity halves N)
```

---

## 3. The FFT Algorithm (Cooley-Tukey)

Evaluate polynomial A(x) = a₀ + a₁x + ... + aₙ₋₁xⁿ⁻¹ at all N-th roots of unity.

**Divide and Conquer:**
Split A into even-indexed and odd-indexed coefficients:
```
A(x) = Aeven(x²) + x · Aodd(x²)

where: Aeven(y) = a₀ + a₂y + a₄y² + ...
       Aodd(y)  = a₁ + a₃y + a₅y² + ...
```

Evaluating A at ω⁰, ω¹, ..., ωᴺ⁻¹ reduces to evaluating Aeven and Aodd at (ω²)⁰, (ω²)¹, ..., (ω²)^(N/2-1) — which are the (N/2)-th roots of unity!

```
╔══════════════════════════════════════════════════════════════════╗
║  BUTTERFLY STEP:                                                 ║
║                                                                  ║
║  For k = 0, 1, ..., N/2 - 1:                                   ║
║    A(ωᵏ)      = Aeven(ω²ᵏ) + ωᵏ · Aodd(ω²ᵏ)                 ║
║    A(ωᵏ⁺ᴺ/²) = Aeven(ω²ᵏ) - ωᵏ · Aodd(ω²ᵏ)                 ║
║                                                                  ║
║  Two outputs from one pair of recursive results!                ║
║  T(N) = 2T(N/2) + O(N) → O(N log N)                           ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 4. FFT Implementation (Complex Numbers)

```cpp
#include <bits/stdc++.h>
using namespace std;

using cd = complex<double>;
const double PI = acos(-1);

// In-place FFT (iterative, bit-reversal)
void fft(vector<cd>& a, bool invert) {
    int n = a.size();
    if (n == 1) return;
    
    // Bit-reversal permutation
    for (int i = 1, j = 0; i < n; i++) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1)
            j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    
    // Butterfly operations
    for (int len = 2; len <= n; len <<= 1) {
        double ang = 2 * PI / len * (invert ? -1 : 1);
        cd wlen(cos(ang), sin(ang));  // primitive root for this level
        
        for (int i = 0; i < n; i += len) {
            cd w(1);
            for (int j = 0; j < len / 2; j++) {
                cd u = a[i + j];              // even part
                cd v = a[i + j + len/2] * w;  // odd part × twiddle factor
                a[i + j] = u + v;
                a[i + j + len/2] = u - v;
                w *= wlen;
            }
        }
    }
    
    if (invert) {
        for (cd& x : a) x /= n;
    }
}

// Polynomial multiplication using FFT
vector<long long> multiply(vector<int>& A, vector<int>& B) {
    vector<cd> fa(A.begin(), A.end()), fb(B.begin(), B.end());
    
    int n = 1;
    while (n < (int)(A.size() + B.size())) n <<= 1;
    fa.resize(n); fb.resize(n);
    
    fft(fa, false);  // Evaluate A at roots of unity
    fft(fb, false);  // Evaluate B at roots of unity
    
    for (int i = 0; i < n; i++)
        fa[i] *= fb[i];  // Pointwise multiplication
    
    fft(fa, true);   // Interpolate (inverse FFT)
    
    vector<long long> result(n);
    for (int i = 0; i < n; i++)
        result[i] = llround(fa[i].real());
    
    return result;
}
```

---

## 5. NTT — FFT with Modular Arithmetic (No Floating Point!)

Problem with FFT: floating point errors for large integers.
Solution: NTT works in modular arithmetic — exact results!

```
╔══════════════════════════════════════════════════════════════════╗
║  NTT: Replace complex roots of unity with MODULAR roots.       ║
║                                                                  ║
║  For prime p = k × 2^m + 1, there exists a primitive root g    ║
║  such that g^((p-1)/n) is an n-th root of unity mod p.         ║
║                                                                  ║
║  Common NTT-friendly primes:                                     ║
║    998244353 = 119 × 2²³ + 1  (most popular, g=3)             ║
║    7340033   = 7 × 2²⁰ + 1   (g=3)                            ║
║    469762049 = 7 × 2²⁶ + 1   (g=3)                            ║
║                                                                  ║
║  Max N for NTT: N must divide (p-1). For 998244353: N ≤ 2²³   ║
╚══════════════════════════════════════════════════════════════════╝
```

```cpp
const int MOD = 998244353;
const int g = 3;  // primitive root of MOD

long long power(long long base, long long exp, long long mod) {
    long long result = 1;
    base %= mod;
    while (exp > 0) {
        if (exp & 1) result = result * base % mod;
        base = base * base % mod;
        exp >>= 1;
    }
    return result;
}

void ntt(vector<long long>& a, bool invert) {
    int n = a.size();
    
    // Bit-reversal permutation (same as FFT)
    for (int i = 1, j = 0; i < n; i++) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    
    for (int len = 2; len <= n; len <<= 1) {
        long long w = invert ? power(g, MOD - 1 - (MOD - 1) / len, MOD)
                             : power(g, (MOD - 1) / len, MOD);
        
        for (int i = 0; i < n; i += len) {
            long long wn = 1;
            for (int j = 0; j < len / 2; j++) {
                long long u = a[i + j];
                long long v = a[i + j + len/2] * wn % MOD;
                a[i + j] = (u + v) % MOD;
                a[i + j + len/2] = (u - v + MOD) % MOD;
                wn = wn * w % MOD;
            }
        }
    }
    
    if (invert) {
        long long n_inv = power(n, MOD - 2, MOD);
        for (long long& x : a) x = x * n_inv % MOD;
    }
}

vector<long long> multiplyMod(vector<long long>& A, vector<long long>& B) {
    vector<long long> fa(A), fb(B);
    int n = 1;
    while (n < (int)(A.size() + B.size())) n <<= 1;
    fa.resize(n); fb.resize(n);
    
    ntt(fa, false);
    ntt(fb, false);
    for (int i = 0; i < n; i++) fa[i] = fa[i] * fb[i] % MOD;
    ntt(fa, true);
    
    return fa;
}
```

---

## 6. Applications

### Counting with Convolution

Many counting problems reduce to polynomial multiplication:

```
╔══════════════════════════════════════════════════════════════════╗
║  PATTERN: If answer[k] = Σ f(i) × g(k-i), that's convolution!║
║                                                                  ║
║  Examples:                                                       ║
║  - "How many ways to roll dice sum = k?" → multiply freq arrays║
║  - "Count pairs with difference d" → multiply shifted arrays    ║
║  - "Big integer multiplication" → coefficients = digits         ║
║  - "Count subsets with sum k" → multiply (1+x) factors         ║
╚══════════════════════════════════════════════════════════════════╝
```

### Example: Count pairs with sum = k

```cpp
// Given arrays A and B, count pairs (i,j) where A[i] + B[j] = k for each k
// This is: count[k] = Σ freq_A[i] × freq_B[k-i] = convolution!

vector<int> freqA(maxVal + 1, 0), freqB(maxVal + 1, 0);
for (int x : A) freqA[x]++;
for (int x : B) freqB[x]++;
// result = multiply(freqA, freqB)
// result[k] = number of pairs summing to k
```

---

## 7. Walkthrough: Polynomial Multiplication

```
A = [1, 2, 3]  (= 1 + 2x + 3x²)
B = [1, 1]     (= 1 + x)

Expected: C = [1, 3, 5, 3]  (= 1 + 3x + 5x² + 3x³)

Step 1: Pad to power of 2 (need size ≥ 3+2-1=4, round up to 4)
  A = [1, 2, 3, 0]
  B = [1, 1, 0, 0]

Step 2: FFT(A) — evaluate at 4th roots of unity (1, i, -1, -i)
  A(1) = 1+2+3+0 = 6
  A(i) = 1+2i+3i²+0 = 1+2i-3 = -2+2i
  A(-1) = 1-2+3-0 = 2
  A(-i) = 1-2i+3(-1)²... = -2-2i
  FFT(A) = [6, -2+2i, 2, -2-2i]

Step 3: FFT(B) — evaluate at same points
  B(1) = 2, B(i) = 1+i, B(-1) = 0, B(-i) = 1-i
  FFT(B) = [2, 1+i, 0, 1-i]

Step 4: Pointwise multiply
  C_hat = [12, (-2+2i)(1+i), 0, (-2-2i)(1-i)]
        = [12, -2-2i+2i+2i², 0, -2+2i-2i+2i²]
        = [12, -2+2(-1), 0, -2+2(-1)]
  Wait let me redo: (-2+2i)(1+i) = -2-2i+2i+2i² = -2+0i+2(-1) = -4
  And (-2-2i)(1-i) = -2+2i-2i+2i² = -2-2 = -4
  C_hat = [12, -4, 0, -4]

Step 5: Inverse FFT
  C = IFFT([12, -4, 0, -4]) = [12-4+0-4, 12-4i+0+4i, ...]/4
  Actually: c[k] = (1/4) Σ C_hat[j] × ω^(-jk)
  c[0] = (12-4+0-4)/4 = 4/4 = 1
  c[1] = (12-4i+0+4i)/4 = 12/4 = 3
  c[2] = (12+4+0+4)/4 = 20/4 = 5  (hmm, let me recalculate)
  
  Actually: [1, 3, 5, 3] ← this is correct by direct computation
  1×1=1, 1×1+2×1=3, 2×1+3×1=5, 3×1=3 ✓
```

---

## 8. When To Use FFT vs NTT

```
╔══════════════════════════════════════════════════════════════════╗
║  FFT (complex numbers):                                          ║
║  ✓ When you need exact integer results ≤ ~10¹⁵                ║
║  ✓ When no modular arithmetic is needed                        ║
║  ✗ Precision issues for very large values (>10¹⁵)             ║
║                                                                  ║
║  NTT (modular):                                                  ║
║  ✓ When answer is mod some prime (especially 998244353)        ║
║  ✓ No precision issues — exact!                                 ║
║  ✗ Only works mod NTT-friendly primes                          ║
║  ✗ For arbitrary mod: use CRT with 3 NTT primes               ║
║                                                                  ║
║  PRACTICAL CHOICE:                                               ║
║  - Competitive programming with mod → NTT                       ║
║  - Need actual integers → FFT with long double                  ║
║  - Very large numbers → NTT with CRT                           ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 9. Complexity

| Operation | Time | Space |
|-----------|------|-------|
| FFT/NTT | O(N log N) | O(N) |
| Polynomial multiplication | O(N log N) | O(N) |
| Naive multiplication | O(N²) | O(N) |

Where N = size of result polynomial (sum of input sizes).

---

## 10. Common Mistakes

1. **Not padding to power of 2** — FFT requires array size to be a power of 2. Pad with zeros.

2. **Precision errors with FFT** — Use `llround()` not `(int)`. For large values, use `long double` or NTT.

3. **Wrong size** — Result of multiplying degree-a and degree-b polynomials has degree a+b. Array size ≥ a+b+1, rounded up to power of 2.

4. **NTT overflow** — Use `long long` for intermediate products in NTT to avoid overflow.

5. **Forgetting inverse FFT normalization** — Divide by N after inverse FFT.

---

## Related Problems
- [CF 632E — Thief in a Shop](https://codeforces.com/contest/632/problem/E) — FFT for subset sum
- [SPOJ POLYMUL](https://www.spoj.com/problems/POLYMUL/) — Template polynomial multiplication
- [CF 993E — Nikita and Order Statistics](https://codeforces.com/contest/993/problem/E) — Clever FFT counting
- [AtCoder — Convolution](https://atcoder.jp/contests/practice2/tasks/practice2_f) — NTT template

## Related Files
- [Convex Hull Trick & Li Chao Tree](Convex_Hull_Trick_LiChao.md) — Another optimization technique
