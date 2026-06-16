# 1D vs 2D DP — How to Decide

> **The answer is simple:** Count your **state variables**. The number of things that change between recursive calls = the number of DP dimensions.

---

## The Decision Process

```mermaid
flowchart TD
    A["Write the recursion"] --> B["What parameters CHANGE between calls?"]
    B --> C{"How many changing parameters?"}
    C -->|"1 (e.g., index OR amount)"| D["1D DP: dp[i]"]
    C -->|"2 (e.g., index + amount,<br/>row + col, i + j)"| E["2D DP: dp[i][j]"]
    C -->|"3 (e.g., day + holding + txns)"| F["3D DP: dp[i][j][k]<br/>(sometimes reducible)"]
    B --> G["Parameters that DON'T change<br/>(array, target) are NOT state"]
```

---

## The Key Question

```
╔════════════════════════════════════════════════════════════════════════╗
║  Ask: "If I know the values of my state variables, can I compute     ║
║  the answer WITHOUT knowing how I got here?"                          ║
║                                                                        ║
║  If YES → those are your state variables → those are your DP dims.  ║
║  If NO → you're missing a state variable. Add one.                   ║
║                                                                        ║
║  EXAMPLES:                                                            ║
║  • Coin Change: knowing 'amount remaining' is enough → 1D            ║
║  • House Robber: knowing 'which house I'm at' is enough → 1D        ║
║  • Coin Change II: knowing 'amount' alone isn't enough (would count  ║
║    permutations). Need 'which coins available' too → 2D              ║
║  • Stock w/ Cooldown: knowing 'day' isn't enough. Need 'am I         ║
║    holding?' → 2D (but second dim is just 0/1 so still small)       ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Pattern Recognition: When It's 1D

**1D DP:** Only ONE thing changes between recursive calls.

| Problem | What Changes | State | DP |
|---------|-------------|-------|-----|
| Climbing Stairs | Current step | `step` | dp[step] |
| Coin Change | Remaining amount | `amount` | dp[amount] |
| House Robber | Current house index | `index` | dp[index] |
| Decode Ways | Position in string | `index` | dp[index] |
| Word Break | Position in string | `index` | dp[index] |
| Max Product Subarray | Position (+ track min/max) | `index` | dp[index] with extra vars |
| Partition Equal Subset Sum | Remaining target | `target` | dp[target] |

### What makes these 1D?

In all cases, the **history doesn't matter** — only the current position or remaining value. For House Robber: "max money starting from house `i`" doesn't care HOW you got to house `i`.

---

## Pattern Recognition: When It's 2D

**2D DP:** TWO things change between recursive calls.

| Problem | What Changes | State | DP |
|---------|-------------|-------|-----|
| Coin Change II | (coin index, remaining amount) | `(i, amt)` | dp[i][amt] |
| LCS | (position in s1, position in s2) | `(i, j)` | dp[i][j] |
| Edit Distance | (position in word1, position in word2) | `(i, j)` | dp[i][j] |
| Interleaving String | (position in s1, position in s2) | `(i, j)` | dp[i][j] |
| Target Sum | (index, current sum) | `(i, sum)` | dp[i][sum] |
| Distinct Subsequences | (position in s, position in t) | `(i, j)` | dp[i][j] |
| Unique Paths | (row, column) | `(r, c)` | dp[r][c] |
| Regular Expression | (position in string, position in pattern) | `(i, j)` | dp[i][j] |

### What makes these 2D?

You're processing **two sequences simultaneously** (LCS, Edit Distance, Interleaving) or you need to track **both position AND some accumulated value** (Target Sum) or you need to **avoid counting duplicates** (Coin Change II needs coin index).

---

## The "2D Disguised as 1D" Trick

Some problems LOOK 2D but can be reduced:

### Example: Partition Equal Subset Sum (LC #416)

**Naive thinking:** 2D — `(index, remaining_target)`. But since we process items one by one in a fixed order, we can collapse the index dimension.

```cpp
// Looks 2D: dp[i][target] = can I form target using items 0..i?
// But we only ever need dp[i-1][...] → collapse to 1D with backward fill!

bool canPartition(vector<int>& nums) {
    int total = accumulate(nums.begin(), nums.end(), 0);
    if (total % 2 != 0) return false;
    int target = total / 2;
    
    vector<bool> dp(target + 1, false);
    dp[0] = true;
    
    for (int num : nums) {
        // Fill BACKWARD to avoid using same item twice
        for (int t = target; t >= num; t--) {
            dp[t] = dp[t] || dp[t - num];
        }
    }
    
    return dp[target];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  WHY backward inner loop?                                             ║
║                                                                        ║
║  If we go forward: dp[t] uses dp[t-num] which was ALREADY updated   ║
║  in this iteration → same item counted MULTIPLE times (unbounded!)    ║
║                                                                        ║
║  If we go backward: dp[t] uses dp[t-num] from the PREVIOUS row      ║
║  (before this item was considered) → each item used at most once     ║
║                                                                        ║
║  This is the 0/1 knapsack pattern:                                    ║
║  • 0/1 knapsack (each item once) → inner loop BACKWARD               ║
║  • Unbounded knapsack (items reusable) → inner loop FORWARD          ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Example 1: Climbing Stairs (1D) vs Unique Paths (2D)

### Climbing Stairs — 1D

```
State: which step am I on? (just one number)
solve(step):
  if step >= n: return step == n ? 1 : 0
  return solve(step + 1) + solve(step + 2)
```

Only ONE parameter changes → 1D.

```cpp
int climbStairs(int n) {
    vector<int> dp(n + 1, 0);
    dp[n] = 1;  // base: at the top
    
    for (int i = n - 1; i >= 0; i--) {
        dp[i] = dp[i + 1];
        if (i + 2 <= n) dp[i] += dp[i + 2];
    }
    return dp[0];
}
```

### Unique Paths — 2D

```
State: (row, col) — which cell am I at?
solve(row, col):
  if row == m-1 && col == n-1: return 1
  ways = 0
  if row + 1 < m: ways += solve(row + 1, col)
  if col + 1 < n: ways += solve(row, col + 1)
  return ways
```

TWO parameters change → 2D.

```cpp
int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, 0));
    dp[m - 1][n - 1] = 1;  // base: destination
    
    for (int i = m - 1; i >= 0; i--) {
        for (int j = n - 1; j >= 0; j--) {
            if (i == m - 1 && j == n - 1) continue;
            if (i + 1 < m) dp[i][j] += dp[i + 1][j];
            if (j + 1 < n) dp[i][j] += dp[i][j + 1];
        }
    }
    return dp[0][0];
}
```

---

## Example 2: Coin Change (1D) vs Coin Change II (2D)

### Coin Change — 1D

**Why 1D?** We want the MINIMUM coins. Order doesn't matter. At each amount, just try all coins — it doesn't matter which coin you "started with."

```
solve(amount):
  try each coin → solve(amount - coin)
```

Only `amount` changes. The coins array is fixed (not a state variable).

### Coin Change II — 2D

**Why 2D?** We want COUNT of combinations. If we just track amount, we'd count `[1,2]` and `[2,1]` as different (permutations). To avoid duplicates, we need to track "which coins are we still allowed to use" → that's the coin index.

```
solve(index, remaining):
  use coin[index] → solve(index, remaining - coin[index])
  skip coin[index] → solve(index + 1, remaining)
```

Both `index` AND `remaining` change → 2D.

```
╔════════════════════════════════════════════════════════════════════════╗
║  WHEN TO ADD A STATE VARIABLE:                                        ║
║                                                                        ║
║  Ask: "Does the ORDER in which I process items matter?"              ║
║                                                                        ║
║  • Coin Change: min coins doesn't depend on order → 1D               ║
║  • Coin Change II: combination count DOES (to avoid duplicates) → 2D ║
║                                                                        ║
║  Ask: "Can different paths to the same 'state' give different         ║
║  future answers?"                                                     ║
║                                                                        ║
║  • House Robber: at house i, future is same regardless of past → 1D  ║
║  • Stock w/ Cooldown: at day i, future DEPENDS on whether I'm        ║
║    holding a stock → need second state (holding) → 2D                ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Example 3: Word Break (1D) — Why NOT 2D?

**Problem:** Can `"leetcode"` be segmented into dict words `["leet", "code"]`?

You might think: "I'm checking substrings, so I need (start, end) = 2D."

**But no!** At each position `i`, we check all possible word lengths ending at `i`. The state is just "can we successfully segment `s[0..i-1]`?"

```
dp[i] = can we break s[0..i-1] into dictionary words?

For each position i, try all words that END at position i:
  dp[i] = OR over all words w: dp[i - len(w)] && s[i-len(w)..i-1] in dict
```

Only ONE value matters: position. The dictionary is fixed. → 1D.

```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    int n = s.size();
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    vector<bool> dp(n + 1, false);
    dp[0] = true;  // empty string is always "breakable"
    
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            if (dp[j] && dict.count(s.substr(j, i - j))) {
                dp[i] = true;
                break;
            }
        }
    }
    
    return dp[n];
}
```

---

## Decision Flowchart

```mermaid
flowchart TD
    A["Write recursion: what parameters change?"] --> B{"How many parameters change?"}
    B -->|1| C["1D DP"]
    B -->|2| D["2D DP"]
    B -->|3+| E["3D DP<br/>(try to reduce)"]
    
    C --> C1["Examples:<br/>• amount<br/>• index<br/>• target remaining"]
    D --> D1["Examples:<br/>• (i in s1, j in s2)<br/>• (index, amount)<br/>• (row, col)<br/>• (day, holding)"]
    E --> E1["Examples:<br/>• (day, txns, holding)<br/>• (i, j, k remaining)<br/>Often 3rd dim is small (0/1)"]
    
    D --> D2{"Is one dimension tiny (0/1/2)?"}
    D2 -->|"Yes (e.g., holding=0/1)"| D3["Technically 2D but<br/>can use 2-3 variables<br/>instead of full table"]
    D2 -->|No| D4["Full 2D table needed"]
```

---

## Red Flags That Tell You It's 2D

1. **Two strings/arrays being compared** → almost always 2D (LCS, Edit Distance, Interleaving)
2. **"Count combinations, not permutations"** → need item index as second state
3. **Grid problem** → (row, col) naturally 2D
4. **"Must cooldown / limited transactions / holding state"** → extra boolean/counter dimension
5. **Substring problems with both endpoints varying** → (start, end) 2D

## Red Flags That Tell You It's 1D

1. **Single sequence, single scan** → position is enough
2. **"Minimum/maximum to reach a target"** → just the target value
3. **"Can I reach state X?"** → dp[X] boolean
4. **Order of items doesn't affect the answer** → just track cumulative state
5. **Each element contributes independently** → dp[i] = f(dp[i-1], dp[i-2], ...)
