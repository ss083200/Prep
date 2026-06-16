# Problem 23: Stone Game — Nim & Grundy (Game Theory)

## Problem Statement
Two players take turns removing stones from piles. In standard Nim, you can remove any positive number from one pile. In the variant (Subtraction Game), you can remove 1, 2, or 3 stones from one pile. The player who takes the last stone wins. Determine who wins with optimal play.

**Constraints:** N piles, pile sizes ≤ 10⁶

---

## Standard Nim

```
╔══════════════════════════════════════════════════════════════════╗
║  NIM THEOREM (Sprague-Grundy):                                  ║
║                                                                  ║
║  XOR all pile sizes: G = a[1] ⊕ a[2] ⊕ ... ⊕ a[N]            ║
║                                                                  ║
║  If G ≠ 0 → First player WINS                                  ║
║  If G = 0 → Second player WINS                                 ║
║                                                                  ║
║  Strategy: make a move that forces XOR to 0 for opponent       ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Why XOR Works

```
Properties of XOR game:
1. Terminal position (all zeros) has XOR = 0 ← losing for player to move
2. From any position with XOR ≠ 0, there exists a move to XOR = 0
3. From any position with XOR = 0, every move leads to XOR ≠ 0

Example: Piles = [3, 5, 6]
  XOR = 3 ⊕ 5 ⊕ 6 = 011 ⊕ 101 ⊕ 110 = 000... 
  Wait: 011 ⊕ 101 = 110, then 110 ⊕ 110 = 000
  XOR = 0 → Second player wins!

Example: Piles = [4, 7, 2]
  XOR = 100 ⊕ 111 ⊕ 010 = 001
  XOR ≠ 0 → First player wins!
  Strategy: Find pile where (pile ⊕ XOR) < pile
    4 ⊕ 1 = 5 > 4 ✗
    7 ⊕ 1 = 6 < 7 ✓ → Reduce pile 2 from 7 to 6
    New state: [4, 6, 2], XOR = 100 ⊕ 110 ⊕ 010 = 000 ✓
```

---

## Subtraction Game (remove 1, 2, or 3)

```
When moves are restricted to set S = {1, 2, 3}:

Compute Grundy numbers for a single pile:
  g(0) = 0  (terminal, losing)
  g(n) = mex({g(n-1), g(n-2), g(n-3)})
  
  n:    0  1  2  3  4  5  6  7  8  ...
  g(n): 0  1  2  3  0  1  2  3  0  ...
  
  Pattern: g(n) = n % 4

For S = {1,2,3}: Grundy number = n mod (max_move + 1) = n mod 4

Multiple piles: XOR all Grundy numbers
  piles = [5, 7, 3]
  g(5)=1, g(7)=3, g(3)=3
  Total = 1 ⊕ 3 ⊕ 3 = 1 ≠ 0 → First player wins
```

---

## Visualization: Grundy Number Computation

```
Subtraction set S = {1, 3, 4}:

n=0: no moves → g(0) = 0
n=1: can reach {0} → g(1) = mex({0}) = 1
n=2: can reach {1} → g(2) = mex({1}) = 0
n=3: can reach {2,0} → g(3) = mex({0,0}) = mex({0}) = 1
     Wait: reach n-1=2(g=0), n-3=0(g=0)
     g(3) = mex({g(2), g(0)}) = mex({0, 0}) = 1

Let me redo more carefully:
n=0: g=0
n=1: reach {n-1=0} → mex({g(0)}) = mex({0}) = 1
n=2: reach {n-1=1} (can't do -3,-4 from 2) → mex({g(1)}) = mex({1}) = 0
n=3: reach {n-1=2, n-3=0} → mex({g(2),g(0)}) = mex({0,0}) = 1
n=4: reach {n-1=3, n-3=1, n-4=0} → mex({g(3),g(1),g(0)}) = mex({1,1,0}) = 2
n=5: reach {n-1=4, n-3=2, n-4=1} → mex({g(4),g(2),g(1)}) = mex({2,0,1}) = 3
n=6: reach {n-1=5, n-3=3, n-4=2} → mex({g(5),g(3),g(2)}) = mex({3,1,0}) = 2
n=7: reach {n-1=6, n-3=4, n-4=3} → mex({g(6),g(4),g(3)}) = mex({2,2,1}) = 0

n:    0  1  2  3  4  5  6  7  ...
g(n): 0  1  0  1  2  3  2  0  ...

(May or may not be periodic — compute enough values)
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    cin >> n;
    
    // Subtraction set
    int m;
    cin >> m;
    vector<int> S(m);
    for (int i = 0; i < m; i++) cin >> S[i];
    
    // Read pile sizes
    vector<int> piles(n);
    int maxPile = 0;
    for (int i = 0; i < n; i++) {
        cin >> piles[i];
        maxPile = max(maxPile, piles[i]);
    }
    
    // Compute Grundy numbers up to maxPile
    vector<int> grundy(maxPile + 1, 0);
    for (int x = 1; x <= maxPile; x++) {
        set<int> reachable;
        for (int s : S) {
            if (x - s >= 0) {
                reachable.insert(grundy[x - s]);
            }
        }
        // mex: minimum excludant
        int mex = 0;
        while (reachable.count(mex)) mex++;
        grundy[x] = mex;
    }
    
    // XOR all pile Grundy values
    int xorSum = 0;
    for (int p : piles)
        xorSum ^= grundy[p];
    
    if (xorSum != 0)
        cout << "First player wins\n";
    else
        cout << "Second player wins\n";
    
    return 0;
}
```

---

## Standard Nim (Simplified)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    int xorSum = 0;
    for (int i = 0; i < n; i++) {
        int a;
        cin >> a;
        xorSum ^= a;
    }
    cout << (xorSum ? "First" : "Second") << " wins\n";
}
```

---

## Common Variants

| Game | Grundy Value |
|------|--------------|
| Standard Nim (remove any) | g(n) = n |
| Remove 1..k | g(n) = n % (k+1) |
| Wythoff's game (2 piles) | Cold positions: (⌊φk⌋, ⌊φ²k⌋) |
| Staircase Nim | XOR of odd-indexed piles |
| Fibonacci Nim | Zeckendorf representation |

---

## Complexity
| Operation | Time |
|-----------|------|
| Compute Grundy (one pile) | O(max_pile × |S|) |
| XOR all piles | O(N) |
| **Total** | **O(M × |S| + N)** |

---

## Key Takeaways
- Standard Nim: winner = (XOR of piles ≠ 0)
- Subtraction game: compute Grundy numbers iteratively using mex
- Multiple piles: XOR individual Grundy values (Sprague-Grundy theorem)
- Many games have periodic Grundy sequences — look for patterns to avoid computing all values
- mex({reachable Grundy values}) determines each position's value

## Related
- [Game Theory & Grundy Concept](../Concepts/Game_Theory_Grundy.md)
- [Problem 24: Game on Graph](24_Game_On_Graph.md)
- [Problem 25: Composite Game](25_Composite_Game.md)
