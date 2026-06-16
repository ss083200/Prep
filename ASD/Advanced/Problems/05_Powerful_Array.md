# Problem 5: Powerful Array (CF 86D)

## Problem Statement
Given an array `a[1..N]` and Q queries [l, r], for each query compute:
**Power(l,r) = Σ cnt(x)² × x** for all values x appearing in [l, r], where cnt(x) = frequency of x in [l, r].

**Constraints:** N, Q ≤ 2×10⁵, 1 ≤ a[i] ≤ 10⁶

---

## Why This Problem?
This is a classic Mo's algorithm problem because:
- The "power" function can't be computed with prefix sums
- But adding/removing ONE element efficiently updates the answer
- When we add element x: new contribution = (cnt+1)²×x - cnt²×x = (2×cnt+1)×x

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  Mo's with CONTRIBUTION TRACKING:                               ║
║                                                                  ║
║  Current answer = Σ cnt(x)² × x                                ║
║                                                                  ║
║  ADD element with value x:                                      ║
║    Old contribution of x: cnt² × x                             ║
║    New contribution: (cnt+1)² × x                               ║
║    Delta: ((cnt+1)² - cnt²) × x = (2×cnt + 1) × x            ║
║    → answer += (2×cnt + 1) × x; cnt++                         ║
║                                                                  ║
║  REMOVE element with value x:                                   ║
║    Delta: (cnt² - (cnt-1)²) × x = (2×cnt - 1) × x            ║
║    → answer -= (2×cnt - 1) × x; cnt--                         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Array: [1, 2, 1, 3, 1, 2]

Query [1, 5]: values = {1, 2, 1, 3, 1}
  cnt(1)=3, cnt(2)=1, cnt(3)=1
  Power = 3²×1 + 1²×2 + 1²×3 = 9 + 2 + 3 = 14

Mo's processing step by step for building [1,5]:
  Add a[1]=1: cnt[1]=0→1, answer += (2×0+1)×1 = 1.  Answer=1
  Add a[2]=2: cnt[2]=0→1, answer += (2×0+1)×2 = 2.  Answer=3
  Add a[3]=1: cnt[1]=1→2, answer += (2×1+1)×1 = 3.  Answer=6
  Add a[4]=3: cnt[3]=0→1, answer += (2×0+1)×3 = 3.  Answer=9
  Add a[5]=1: cnt[1]=2→3, answer += (2×2+1)×1 = 5.  Answer=14 ✓

Now extend to [1, 6]:
  Add a[6]=2: cnt[2]=1→2, answer += (2×1+1)×2 = 6.  Answer=20
  Check: 3²×1 + 2²×2 + 1²×3 = 9+8+3 = 20 ✓

Shrink to [2, 6]:
  Remove a[1]=1: cnt[1]=3→2, answer -= (2×3-1)×1 = 5. Answer=15
  Check: 2²×1 + 2²×2 + 1²×3 = 4+8+3 = 15 ✓
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, q;
    cin >> n >> q;
    
    vector<int> a(n + 1);
    for (int i = 1; i <= n; i++) cin >> a[i];
    
    int block = max(1, (int)sqrt(n));
    
    vector<array<int, 3>> queries(q);
    for (int i = 0; i < q; i++) {
        cin >> queries[i][0] >> queries[i][1];
        queries[i][2] = i;
    }
    
    sort(queries.begin(), queries.end(), [&](auto& first, auto& second) {
        int blockA = first[0] / block, blockB = second[0] / block;
        if (blockA != blockB) return blockA < blockB;
        // Zigzag optimization: alternate sort direction between blocks
        return (blockA & 1) ? (first[1] > second[1]) : (first[1] < second[1]);
    });
    
    vector<long long> cnt(1000001, 0);
    vector<long long> ans(q);
    long long currentAnswer = 0;
    int curL = 1, curR = 0;
    
    auto add = [&](int idx) {
        long long x = a[idx];
        currentAnswer += (2LL * cnt[x] + 1) * x;
        cnt[x]++;
    };
    
    auto rem = [&](int idx) {
        long long x = a[idx];
        currentAnswer -= (2LL * cnt[x] - 1) * x;
        cnt[x]--;
    };
    
    for (auto& query : queries) {
        int ql = query[0], qr = query[1], qi = query[2];
        
        while (curR < qr) add(++curR);
        while (curL > ql) add(--curL);
        while (curR > qr) rem(curR--);
        while (curL < ql) rem(curL++);
        
        ans[qi] = currentAnswer;
    }
    
    for (int i = 0; i < q; i++)
        cout << ans[i] << "\n";
    
    return 0;
}
```

---

## Complexity
| Component | Time | Space |
|-----------|------|-------|
| Sort | O(Q log Q) | O(Q) |
| Mo's traversal | O((N+Q)√N) | O(max_val) |
| Add/Remove | O(1) each | - |
| **Total** | **O((N+Q)√N)** | **O(N + max_val)** |

---

## Key Takeaways
- The trick: derive the **delta formula** for adding/removing one element
- For f(cnt) = cnt² × x: delta_add = (2cnt+1)×x, delta_remove = (2cnt-1)×x
- This pattern works for any function where you can compute f(cnt+1) - f(cnt) in O(1)
- Always use `long long` — cnt² × x can overflow int easily

## Related
- [Mo's Algorithm Concept](../Concepts/Sqrt_Decomposition_Mos_Algorithm.md)
- [Problem 4: Range Distinct Count](04_Range_Distinct_Count.md)
