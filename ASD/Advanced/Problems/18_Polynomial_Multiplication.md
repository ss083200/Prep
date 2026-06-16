# Problem 18: Polynomial Multiplication (NTT)

## Problem Statement
Given two polynomials A(x) of degree N-1 and B(x) of degree M-1, compute their product C(x) = A(x) × B(x) modulo 998244353.

**Constraints:** N, M ≤ 5×10⁵, 0 ≤ coefficients < 998244353

---

## Why NTT?
Naive polynomial multiplication is O(N²). NTT (Number Theoretic Transform) does it in O(N log N) with exact modular arithmetic — no floating point errors!

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  NTT POLYNOMIAL MULTIPLICATION:                                 ║
║                                                                  ║
║  1. Pad both polynomials to length = next power of 2 ≥ N+M-1  ║
║  2. NTT(A): evaluate A at all n-th roots of unity (mod p)     ║
║  3. NTT(B): evaluate B at all n-th roots of unity (mod p)     ║
║  4. Pointwise multiply: C_hat[i] = A_hat[i] × B_hat[i] mod p ║
║  5. INTT(C_hat): inverse transform to get coefficients of C   ║
║                                                                  ║
║  For p = 998244353 = 119 × 2²³ + 1:                           ║
║    Primitive root g = 3                                         ║
║    Max NTT size: 2²³ ≈ 8.4 million (plenty for CP)           ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
A = [1, 2, 3]  → A(x) = 1 + 2x + 3x²
B = [4, 5]     → B(x) = 4 + 5x
Expected C = [4, 13, 22, 15] → C(x) = 4 + 13x + 22x² + 15x³

Step 1: Pad to size 4 (next power of 2 ≥ 3+2-1=4)
  A = [1, 2, 3, 0]
  B = [4, 5, 0, 0]

Step 2: NTT(A) — evaluate at 4th roots of unity mod 998244353
  ω₄ = 3^((998244353-1)/4) mod 998244353 = 3^249561088 mod p
  (Let's call the evaluations â₀, â₁, â₂, â₃)

Step 3: NTT(B) — same roots

Step 4: ĉᵢ = âᵢ × b̂ᵢ mod p

Step 5: INTT(C_hat) → C = [4, 13, 22, 15]

Verification: 1×4=4, 1×5+2×4=13, 2×5+3×4=22, 3×5=15 ✓
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 998244353;
const int g = 3;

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
    
    // Bit-reversal permutation
    for (int i = 1, j = 0; i < n; i++) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    
    // Butterfly operations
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

vector<long long> multiply(vector<long long>& A, vector<long long>& B) {
    vector<long long> fa(A), fb(B);
    int n = 1;
    while (n < (int)(A.size() + B.size())) n <<= 1;
    fa.resize(n); fb.resize(n);
    
    ntt(fa, false);
    ntt(fb, false);
    for (int i = 0; i < n; i++) fa[i] = fa[i] * fb[i] % MOD;
    ntt(fa, true);
    
    // Trim trailing zeros
    while (fa.size() > 1 && fa.back() == 0) fa.pop_back();
    return fa;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, m;
    cin >> n >> m;
    n++; m++;  // n coefficients for degree n-1 polynomial
    
    vector<long long> A(n), B(m);
    for (int i = 0; i < n; i++) cin >> A[i];
    for (int i = 0; i < m; i++) cin >> B[i];
    
    vector<long long> C = multiply(A, B);
    
    for (int i = 0; i < n + m - 1; i++)
        cout << C[i] << " \n"[i == n + m - 2];
    
    return 0;
}
```

---

## Complexity
| Operation | Time | Space |
|-----------|------|-------|
| NTT | O(N log N) | O(N) |
| Pointwise multiply | O(N) | - |
| Inverse NTT | O(N log N) | - |
| **Total** | **O(N log N)** | **O(N)** |

---

## Key Takeaways
- NTT = FFT but modular — no floating point errors
- Only works with NTT-friendly primes (998244353 is the most common)
- Must pad to power of 2 ≥ (size_A + size_B - 1)
- For non-NTT-friendly moduli: use 3 NTT primes + CRT
- Common use cases: string matching, counting, generating functions

## Related
- [FFT/NTT Concept](../Concepts/FFT_NTT.md)
- [Problem 19: Count Sum Pairs](19_Count_Sum_Pairs.md)
