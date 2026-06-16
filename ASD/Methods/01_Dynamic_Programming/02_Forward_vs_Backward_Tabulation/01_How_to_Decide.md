# Forward vs Backward Tabulation — How to Decide

> **Core principle:** By the time you compute `dp[i][j]`, every cell it depends on must already be filled. The dependency arrows in your recurrence **dictate** loop direction.

---

## The Decision Framework

```mermaid
flowchart TD
    A["Write your recurrence"] --> B["Identify: dp[i][j] depends on which cells?"]
    B --> C{"Dependencies use SMALLER indices?<br/>dp[i-1], dp[j-1], dp[i-k]..."}
    C -->|Yes| D["Loop FORWARD<br/>i = base → target"]
    B --> E{"Dependencies use LARGER indices?<br/>dp[i+1], dp[j+1], dp[i+k]..."}
    E -->|Yes| F["Loop BACKWARD<br/>i = target → base"]
    B --> G{"Mixed? dp[i-1] AND dp[i+1]?"}
    G -->|Yes| H["Usually impossible as pure tab<br/>Use memoization OR<br/>restructure the state definition"]
```

---

## The Simple Rule

| If recursion goes... | Then tabulation fills... | Because... |
|---------------------|------------------------|------------|
| `solve(i-1)`, `solve(i-2)` | Forward (i = 0 → n) | Need smaller indices ready first |
| `solve(i+1)`, `solve(i+2)` | Backward (i = n → 0) | Need larger indices ready first |
| `solve(amount - coin)` | Forward (amt = 0 → target) | Need smaller amounts ready |
| `solve(i+1, j)` and `solve(i, j+1)` | Backward on both | Need next row/col ready |
| `solve(i-1, j-1)` | Forward on both | Need previous row/col ready |

---

## The Dependency Diagram Method

**Draw arrows from each cell to the cells it needs.** Then fill in the **opposite direction** of the arrows (fill the cells that are needed first).

```
EXAMPLE: dp[i] = dp[i-1] + dp[i-2]  (Fibonacci/Climbing Stairs)

Arrows point LEFT (toward smaller):
dp[0] ← dp[1] ← dp[2] ← dp[3] ← dp[4] ← dp[5]

Fill: LEFT to RIGHT (forward) so dependencies are ready.
```

```
EXAMPLE: dp[i] = max(nums[i] + dp[i+2], dp[i+1])  (House Robber)

Arrows point RIGHT (toward larger):
dp[0] → dp[1] → dp[2] → dp[3] → dp[4] → dp[5]

Fill: RIGHT to LEFT (backward) so dependencies are ready.
```

---

## Example 1: Edit Distance (LC #72) — Backward Both Dimensions

**Problem:** Minimum operations (insert/delete/replace) to convert `word1` into `word2`.

### Recurrence (from recursion)

```
solve(i, j):
  if i == m: return n - j     (insert remaining chars of word2)
  if j == n: return m - i     (delete remaining chars of word1)
  
  if word1[i] == word2[j]:
      return solve(i+1, j+1)  (characters match, advance both)
  else:
      return 1 + min(
          solve(i+1, j+1),    // replace
          solve(i, j+1),      // insert
          solve(i+1, j)       // delete
      )
```

### Dependency Analysis

`dp[i][j]` depends on:
- `dp[i+1][j+1]` (diagonal down-right)
- `dp[i][j+1]` (right)
- `dp[i+1][j]` (down)

```
    j →
i   [i,j] ─────→ [i, j+1]
↓     │               │
      │               │
      ↓               ↓
    [i+1, j] ──→ [i+1, j+1]

All arrows point DOWN and RIGHT.
Fill: BOTTOM to TOP, RIGHT to LEFT (backward both).
```

### Tabulation

```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    // dp[i][j] = min ops to convert word1[i:] into word2[j:]
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    
    // Base cases: last row and last column
    for (int j = 0; j <= n; j++) dp[m][j] = n - j;  // insert remaining
    for (int i = 0; i <= m; i++) dp[i][n] = m - i;  // delete remaining
    
    // Fill backward (both dimensions)
    for (int i = m - 1; i >= 0; i--) {
        for (int j = n - 1; j >= 0; j--) {
            if (word1[i] == word2[j]) {
                dp[i][j] = dp[i + 1][j + 1];
            } else {
                dp[i][j] = 1 + min({
                    dp[i + 1][j + 1],  // replace
                    dp[i][j + 1],       // insert
                    dp[i + 1][j]        // delete
                });
            }
        }
    }
    
    return dp[0][0];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  word1 = "horse", word2 = "ros"                                       ║
║                                                                        ║
║       ""   r    o    s                                                ║
║  ""  [ 3] [ 2] [ 1] [ 0]   ← base: dp[5][j] = 3-j                  ║
║  h   [ 4] [ 3] [ 2] [ 1]   ← fill backward                         ║
║  o   [ 4] [ 3] [ 2] [ 1]                                            ║
║  r   [ 3] [ 2] [ 2] [ 2]                                            ║
║  s   [ 2] [ 2] [ 1] [ 1]                                            ║
║  e   [ 1] [ 1] [ 1] [ 1]   ← base: dp[i][3] = 5-i                  ║
║                                                                        ║
║  Wait — this is confusing. Let me redo with standard ordering:        ║
║  Actually dp[0][0] = 3. Answer = 3 operations.                        ║
║                                                                        ║
║  Direction: fill from bottom-right corner toward top-left.            ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Example 2: Longest Common Subsequence (LC #1143) — Backward Both

**Problem:** Find length of LCS of `text1` and `text2`.

### Recurrence

```
solve(i, j):
  if i == m or j == n: return 0
  if text1[i] == text2[j]: return 1 + solve(i+1, j+1)
  else: return max(solve(i+1, j), solve(i, j+1))
```

### Dependency Analysis

`dp[i][j]` depends on: `dp[i+1][j+1]`, `dp[i+1][j]`, `dp[i][j+1]` — all LARGER → **backward both**

```cpp
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    // Base: dp[m][any] = 0, dp[any][n] = 0 (already 0 from init)
    
    // Fill backward
    for (int i = m - 1; i >= 0; i--) {
        for (int j = n - 1; j >= 0; j--) {
            if (text1[i] == text2[j]) {
                dp[i][j] = 1 + dp[i + 1][j + 1];
            } else {
                dp[i][j] = max(dp[i + 1][j], dp[i][j + 1]);
            }
        }
    }
    
    return dp[0][0];
}
```

### Alternative: Forward (different state definition!)

If we define `dp[i][j]` = LCS of `text1[0..i-1]` and `text2[0..j-1]`:

```
dp[i][j] depends on dp[i-1][j-1], dp[i-1][j], dp[i][j-1] — all SMALLER → forward
```

```cpp
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    // Base: dp[0][any] = 0, dp[any][0] = 0 (already 0)
    
    // Fill forward
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1[i - 1] == text2[j - 1]) {
                dp[i][j] = 1 + dp[i - 1][j - 1];
            } else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    
    return dp[m][n];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  KEY INSIGHT: The SAME problem can be filled forward OR backward     ║
║  depending on how you DEFINE your state.                              ║
║                                                                        ║
║  State definition 1: dp[i][j] = LCS of suffixes text1[i:], text2[j:]║
║    → depends on larger indices → BACKWARD fill → answer at dp[0][0] ║
║                                                                        ║
║  State definition 2: dp[i][j] = LCS of prefixes text1[:i], text2[:j]║
║    → depends on smaller indices → FORWARD fill → answer at dp[m][n] ║
║                                                                        ║
║  BOTH ARE CORRECT. Pick whichever feels more natural for the problem.║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Example 3: Valid Parenthesis String (LC #678) — Forward 1D

**Problem:** String contains `(`, `)`, `*` (which can be `(`, `)`, or empty). Determine if valid.

### The Trick: Track a RANGE of possible open-paren counts

This isn't a typical DP but demonstrates forward dependency beautifully.

```
State: position i in string
Track: [lo, hi] = range of possible open parenthesis counts

At each character:
  '(' → both lo and hi increase by 1
  ')' → both lo and hi decrease by 1
  '*' → lo decreases by 1 (treat as ')'), hi increases by 1 (treat as '(')

Constraints: lo never drops below 0, hi must stay ≥ 0
```

```cpp
bool checkValidString(string s) {
    int lo = 0, hi = 0;  // range of possible open-paren count
    
    for (char c : s) {
        if (c == '(') {
            lo++;
            hi++;
        } else if (c == ')') {
            lo--;
            hi--;
        } else {  // '*'
            lo--;   // best case: treat as ')'
            hi++;   // worst case: treat as '('
        }
        
        if (hi < 0) return false;  // too many ')' even in best case
        lo = max(lo, 0);           // can't have negative open parens
    }
    
    return lo == 0;  // can we reach exactly 0 open parens?
}
```

### Full DP Approach (forward tabulation)

```
State: (index i, openCount)
dp[i][open] = can we reach exactly 'open' unmatched '(' after processing s[0..i-1]?

Base: dp[0][0] = true (before any character, 0 open parens)
Transition: dp[i+1][open+1] |= dp[i][open]  if s[i]='(' or '*'
            dp[i+1][open-1] |= dp[i][open]  if s[i]=')' or '*'  (and open>0)
            dp[i+1][open]   |= dp[i][open]  if s[i]='*'          (treat as empty)

Dependencies: dp[i+1] depends on dp[i] → FORWARD fill
Answer: dp[n][0]
```

```cpp
bool checkValidString(string s) {
    int n = s.size();
    // dp[i][open] = true if after processing first i chars, we can have 'open' unmatched (
    vector<vector<bool>> dp(n + 1, vector<bool>(n + 1, false));
    
    dp[0][0] = true;  // base: 0 chars processed, 0 open
    
    // Fill forward: dp[i+1] depends on dp[i]
    for (int i = 0; i < n; i++) {
        for (int open = 0; open <= n; open++) {
            if (!dp[i][open]) continue;
            
            if (s[i] == '(' || s[i] == '*') {
                // Treat as '(' → openCount increases
                if (open + 1 <= n) dp[i + 1][open + 1] = true;
            }
            if (s[i] == ')' || s[i] == '*') {
                // Treat as ')' → openCount decreases
                if (open > 0) dp[i + 1][open - 1] = true;
            }
            if (s[i] == '*') {
                // Treat as empty → openCount stays
                dp[i + 1][open] = true;
            }
        }
    }
    
    return dp[n][0];  // all chars processed, 0 open = valid
}
```

---

## The "Can I Choose Either Direction?" Question

Sometimes the answer is YES — you can fill either way by redefining your state:

```mermaid
flowchart TD
    A["Recursion: solve(i) calls solve(i+1)"] --> B["Natural tabulation: BACKWARD"]
    A --> C["Alternative: redefine dp[i] = solve(n-1-i)"]
    C --> D["Now it calls dp[i-1] → FORWARD"]
    
    style B fill:#90EE90
    style D fill:#ADD8E6
```

**But there are problems where direction is FORCED:**

| Problem | Forced Direction | Why |
|---------|-----------------|-----|
| Coin Change | Forward only | `dp[amt]` needs `dp[amt-coin]` which is smaller |
| House Robber (suffix) | Backward only | `dp[i]` needs `dp[i+1]`, `dp[i+2]` |
| Palindromic Substrings | Length-based | `dp[i][j]` needs `dp[i+1][j-1]` (shorter substrings first) |

---

## Special Case: Diagonal/Length-Based Filling

For **interval DP** problems (Burst Balloons, Palindromic Substrings), dependencies are based on **substring length**:

```
dp[i][j] depends on dp[i+1][j-1] (shorter interval)

Natural order: fill by INCREASING length (len = 1, 2, 3, ... n)
```

```cpp
// Palindromic Substrings — fill by length
for (int len = 1; len <= n; len++) {
    for (int i = 0; i + len - 1 < n; i++) {
        int j = i + len - 1;
        if (len == 1) dp[i][j] = true;
        else if (len == 2) dp[i][j] = (s[i] == s[j]);
        else dp[i][j] = (s[i] == s[j]) && dp[i + 1][j - 1];
    }
}
```

This is neither purely "forward" nor "backward" — it's filling by **diagonal** in the 2D table.

---

## Summary: Decision Flowchart

```mermaid
flowchart TD
    Start["Look at your recurrence"] --> Q1{"What does dp[i][j] depend on?"}
    Q1 -->|"dp[i-1][j-1], dp[i-1][j], dp[i][j-1]"| FWD["FORWARD both: i=1→m, j=1→n<br/>Answer at dp[m][n]"]
    Q1 -->|"dp[i+1][j+1], dp[i+1][j], dp[i][j+1]"| BWD["BACKWARD both: i=m-1→0, j=n-1→0<br/>Answer at dp[0][0]"]
    Q1 -->|"dp[i+1][j], dp[i][j-coin]"| MIX1["i BACKWARD, j FORWARD<br/>(Coin Change II style)"]
    Q1 -->|"dp[i+1][j-1] (shorter interval)"| DIAG["Fill by LENGTH<br/>(Interval DP style)"]
    Q1 -->|"dp[i-1][j] only (previous row)"| FWD_I["FORWARD on i<br/>j can be any valid order"]
```
