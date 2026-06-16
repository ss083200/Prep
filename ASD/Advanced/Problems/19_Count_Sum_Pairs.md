# Problem 19: Count Sum Pairs (FFT Convolution)

## Problem Statement
Given an array `a[1..N]` of positive integers, for each value S from 2 to 2×max(a), count the number of pairs (i, j) with i < j such that `a[i] + a[j] = S`.

**Constraints:** N ≤ 10⁵, 1 ≤ a[i] ≤ 10⁵

---

## Why FFT/NTT?
The pair-sum count for value S is: `count[S] = Σ freq[x] × freq[S-x]` — this is exactly a **convolution**! FFT computes all values of count[] simultaneously in O(M log M) where M = max value.

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  CONVOLUTION FOR PAIR COUNTING:                                 ║
║                                                                  ║
║  1. Build frequency array: freq[x] = count of x in array      ║
║  2. Convolve freq with itself: conv[S] = Σ freq[i]×freq[S-i]  ║
║     This counts ORDERED pairs (including i=j pairs)            ║
║  3. Fix: subtract self-pairs (where both from same element):   ║
║     conv[2×a[i]] -= 1 for each element                        ║
║  4. Divide by 2 for unordered pairs                            ║
║                                                                  ║
║  Result: answer[S] = (conv[S] - self_pairs[S]) / 2            ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Array: [1, 2, 2, 3]
freq = [0, 1, 2, 1, 0, ...]  (freq[1]=1, freq[2]=2, freq[3]=1)

Convolution freq * freq:
  conv[2] = freq[1]×freq[1] = 1          (pairs summing to 2: (1,1))
  conv[3] = freq[1]×freq[2] + freq[2]×freq[1] = 4  (pairs: (1,2),(2,1))
  conv[4] = freq[1]×freq[3] + freq[2]×freq[2] + freq[3]×freq[1] = 1+4+1=6
  conv[5] = freq[2]×freq[3] + freq[3]×freq[2] = 4
  conv[6] = freq[3]×freq[3] = 1

Subtract self-pairs (element paired with itself):
  conv[2×1=2] -= 1  → conv[2] = 1-1 = 0
  conv[2×2=4] -= 1  → conv[4] = 6-1 = 5... wait, we have TWO 2s
  conv[2×2=4] -= 1 (second 2)  → conv[4] = 6-2 = 4
  conv[2×3=6] -= 1  → conv[6] = 1-1 = 0

After: conv = [0, 0, 0, 4, 4, 4, 0]

Divide by 2 (unordered pairs):
  answer = [0, 0, 0, 2, 2, 2, 0]

Verify: 
  Sum=3: pairs (1,2),(1,2) → 2 ✓ (indices (0,1),(0,2))
  Sum=4: pairs (1,3),(2,2) → 2 ✓ (indices (0,3),(1,2))
  Sum=5: pairs (2,3),(2,3) → 2 ✓ (indices (1,3),(2,3))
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
                long long u = a[i + j], v = a[i + j + len/2] * wn % MOD;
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

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    cin >> n;
    
    vector<int> a(n);
    int maxVal = 0;
    for (int i = 0; i < n; i++) {
        cin >> a[i];
        maxVal = max(maxVal, a[i]);
    }
    
    // Build frequency array
    vector<long long> freq(maxVal + 1, 0);
    for (int x : a) freq[x]++;
    
    // Convolve freq with itself
    int sz = 1;
    while (sz <= 2 * maxVal) sz <<= 1;
    
    vector<long long> f(sz, 0);
    for (int i = 0; i <= maxVal; i++) f[i] = freq[i];
    
    ntt(f, false);
    for (int i = 0; i < sz; i++) f[i] = f[i] * f[i] % MOD;
    ntt(f, true);
    
    // Subtract self-pairs
    for (int x : a) {
        f[2 * x] = (f[2 * x] - 1 + MOD) % MOD;
    }
    
    // Divide by 2 (unordered pairs)
    long long inv2 = power(2, MOD - 2, MOD);
    for (int s = 2; s <= 2 * maxVal; s++) {
        f[s] = f[s] * inv2 % MOD;
    }
    
    // Output
    for (int s = 2; s <= 2 * maxVal; s++) {
        if (f[s] > 0) {
            cout << "Sum " << s << ": " << f[s] << " pairs\n";
        }
    }
    
    return 0;
}
```

---

## When Modular Arithmetic Isn't Needed

If you need exact counts (not mod p), use FFT with doubles or long doubles:

```cpp
// For exact counts up to ~10^15, use long double FFT
#include <complex>
using cd = complex<long double>;
// ... (standard FFT with complex numbers, round results)
```

---

## Complexity
| Step | Time |
|------|------|
| Build freq | O(N) |
| NTT (self-convolution) | O(M log M) |
| Fix self-pairs | O(N) |
| **Total** | **O(N + M log M)** |

Where M = 2 × max(a[i]).

---

## Key Takeaways
- Pair-sum counting = self-convolution of frequency array
- Must fix: subtract self-pairs (same element paired with itself) and divide by 2 for unordered pairs
- This pattern generalizes: any "count pairs with property = sum" → convolution
- Similar applications: count (i,j) where a[i]-a[j]=d (shift one array), or a[i]×a[j]=k (use log trick)

## Related
- [FFT/NTT Concept](../Concepts/FFT_NTT.md)
- [Problem 18: Polynomial Multiplication](18_Polynomial_Multiplication.md)
