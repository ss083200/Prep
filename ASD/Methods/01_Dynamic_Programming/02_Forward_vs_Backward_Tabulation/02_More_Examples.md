# Forward vs Backward — More Examples

---

## Example 4: Distinct Subsequences (LC #115) — Backward Fill

**Problem:** Given `s = "rabbbit"` and `t = "rabbit"`, count distinct subsequences of `s` that equal `t`.

### Recurrence

```
solve(i, j):  // i = position in s, j = position in t
  if j == n: return 1          // matched all of t
  if i == m: return 0          // ran out of s
  
  if s[i] == t[j]:
      return solve(i+1, j+1)   // use this char (match)
           + solve(i+1, j)     // skip this char (don't match)
  else:
      return solve(i+1, j)     // must skip
```

### Dependencies

`dp[i][j]` depends on `dp[i+1][j+1]` and `dp[i+1][j]` — **both larger** → **backward**

```cpp
int numDistinct(string s, string t) {
    int m = s.size(), n = t.size();
    // dp[i][j] = distinct subsequences of s[i:] that equal t[j:]
    vector<vector<unsigned long long>> dp(m + 1, vector<unsigned long long>(n + 1, 0));
    
    // Base: t fully matched (j == n) → 1 way regardless of remaining s
    for (int i = 0; i <= m; i++) {
        dp[i][n] = 1;
    }
    // Base: s exhausted but t not (i == m, j < n) → 0 (already 0)
    
    // Fill backward
    for (int i = m - 1; i >= 0; i--) {
        for (int j = n - 1; j >= 0; j--) {
            if (s[i] == t[j]) {
                dp[i][j] = dp[i + 1][j + 1]   // match: advance both
                         + dp[i + 1][j];       // skip: advance only s
            } else {
                dp[i][j] = dp[i + 1][j];      // skip: advance only s
            }
        }
    }
    
    return dp[0][0];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  s = "rab", t = "ab"                                                  ║
║                                                                        ║
║       j=0(a) j=1(b) j=2("")                                          ║
║  i=0(r) [1]   [1]   [1]    ← s[0]='r'≠'a', just copy dp[1][0]      ║
║  i=1(a) [1]   [1]   [1]    ← s[1]='a'=='a', dp[2][1]+dp[2][0]      ║
║  i=2(b) [0]   [1]   [1]    ← s[2]='b'=='b', dp[3][2]+dp[3][1]      ║
║  i=3("") [0]  [0]   [1]    ← base cases                             ║
║                                                                        ║
║  Answer: dp[0][0] = 1 ✓                                              ║
║  Fill direction: bottom-right → top-left                              ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Example 5: Buy & Sell Stock with Cooldown (LC #309) — Backward with State

**Problem:** Can buy/sell multiple times but must cooldown 1 day after selling.

### Recurrence

```
State: (day, holding)  where holding = {0: not holding, 1: holding stock}

solve(day, holding):
  if day >= n: return 0
  
  if holding:
      sell = prices[day] + solve(day + 2, 0)    // sell, skip cooldown day
      hold = solve(day + 1, 1)                   // do nothing
      return max(sell, hold)
  else:
      buy = -prices[day] + solve(day + 1, 1)    // buy
      skip = solve(day + 1, 0)                   // do nothing
      return max(buy, skip)
```

### Dependencies

`dp[day]` depends on `dp[day+1]` and `dp[day+2]` — **larger** → **backward**

```cpp
int maxProfit(vector<int>& prices) {
    int n = prices.size();
    if (n <= 1) return 0;
    
    // dp[i][0] = max profit from day i onward, NOT holding
    // dp[i][1] = max profit from day i onward, HOLDING
    vector<vector<int>> dp(n + 2, vector<int>(2, 0));  // +2 for day+2 access
    
    // Base: dp[n][0] = dp[n][1] = 0 (no more trading days)
    // Already initialized to 0
    
    // Fill backward
    for (int day = n - 1; day >= 0; day--) {
        // If holding stock
        int sell = prices[day] + dp[day + 2][0];   // sell → cooldown → day+2
        int holdKeep = dp[day + 1][1];             // keep holding
        dp[day][1] = max(sell, holdKeep);
        
        // If not holding
        int buy = -prices[day] + dp[day + 1][1];   // buy
        int doNothing = dp[day + 1][0];            // skip
        dp[day][0] = max(buy, doNothing);
    }
    
    return dp[0][0];  // start on day 0, not holding
}
```

---

## Example 6: Longest Increasing Subsequence (LC #300) — Forward (Quadratic)

**Problem:** Find length of longest strictly increasing subsequence.

### Recurrence (different structure!)

```
dp[i] = length of LIS ending at index i

For each i, look at ALL j < i:
  if nums[j] < nums[i]:
      dp[i] = max(dp[i], dp[j] + 1)
```

### Dependencies

`dp[i]` depends on `dp[j]` where `j < i` — **smaller** → **forward**

```cpp
int lengthOfLIS(vector<int>& nums) {
    int n = nums.size();
    // dp[i] = length of LIS ending at index i
    vector<int> dp(n, 1);  // base: each element alone is LIS of length 1
    
    int longest = 1;
    
    // Fill forward: dp[i] depends on dp[j] where j < i
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                dp[i] = max(dp[i], dp[j] + 1);
            }
        }
        longest = max(longest, dp[i]);
    }
    
    return longest;
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  nums = [10, 9, 2, 5, 3, 7, 101, 18]                                ║
║                                                                        ║
║  dp[0] = 1 (just 10)                                                 ║
║  dp[1] = 1 (just 9, no smaller element before it with increasing)    ║
║  dp[2] = 1 (just 2)                                                  ║
║  dp[3] = 2 (2 < 5, so dp[2]+1 = 2)  → LIS: [2, 5]                  ║
║  dp[4] = 2 (2 < 3, so dp[2]+1 = 2)  → LIS: [2, 3]                  ║
║  dp[5] = 3 (2<7→dp[2]+1=2, 5<7→dp[3]+1=3, 3<7→dp[4]+1=3) → [2,5,7]║
║  dp[6] = 4 (any<101, best is dp[5]+1=4) → [2,5,7,101]              ║
║  dp[7] = 4 (2<18→2, 5<18→3, 3<18→3, 7<18→dp[5]+1=4)               ║
║                                                                        ║
║  longest = 4                                                          ║
║  Fill: left to right. Each cell looks ONLY at cells to its left.     ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## The Tricky Cases: When Direction Isn't Obvious

### Case 1: Palindromic Substrings (LC #647) — Fill by LENGTH

`dp[i][j]` = is `s[i..j]` a palindrome?

Dependencies: `dp[i][j]` depends on `dp[i+1][j-1]` — this is **neither fully forward nor backward**. It's a shorter interval.

```
Solution: Fill by INCREASING substring length.
```

```cpp
int countSubstrings(string s) {
    int n = s.size(), count = 0;
    vector<vector<bool>> dp(n, vector<bool>(n, false));
    
    // Fill by length (diagonal direction in table)
    for (int len = 1; len <= n; len++) {
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            
            if (len == 1) {
                dp[i][j] = true;
            } else if (len == 2) {
                dp[i][j] = (s[i] == s[j]);
            } else {
                dp[i][j] = (s[i] == s[j]) && dp[i + 1][j - 1];
            }
            
            if (dp[i][j]) count++;
        }
    }
    
    return count;
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  Filling order in the 2D table for "aba":                             ║
║                                                                        ║
║         j=0   j=1   j=2                                              ║
║  i=0   [T]¹  [ ]²  [ ]³    Superscripts = fill order               ║
║  i=1         [T]¹  [ ]²                                              ║
║  i=2               [T]¹    ← len=1 filled first (diagonal)          ║
║                                                                        ║
║  len=1: dp[0][0]=T, dp[1][1]=T, dp[2][2]=T  (main diagonal)        ║
║  len=2: dp[0][1]=(a==b)?=F, dp[1][2]=(b==a)?=F  (next diagonal)    ║
║  len=3: dp[0][2]=(a==a) && dp[1][1]=T → TRUE                        ║
║                                                                        ║
║  Fill direction: diagonal by diagonal (increasing length)            ║
╚════════════════════════════════════════════════════════════════════════╝
```

### Alternative: i backward, j forward (also works!)

Since `dp[i][j]` needs `dp[i+1][j-1]`:
- Need `i+1` ready → fill `i` backward
- Need `j-1` ready → fill `j` forward

```cpp
for (int i = n - 1; i >= 0; i--) {          // i backward
    for (int j = i; j < n; j++) {             // j forward (starting at i)
        if (s[i] == s[j] && (j - i <= 2 || dp[i + 1][j - 1])) {
            dp[i][j] = true;
            count++;
        }
    }
}
```

Both approaches are valid!

---

## Summary Table

| Problem | Dependencies | Fill Direction | Answer Location |
|---------|-------------|----------------|-----------------|
| Coin Change | dp[amt-coin] | Forward | dp[amount] |
| House Robber | dp[i+1], dp[i+2] | Backward | dp[0] |
| Edit Distance | dp[i+1][j], dp[i][j+1], dp[i+1][j+1] | Backward both | dp[0][0] |
| LCS | dp[i+1][j+1], dp[i+1][j], dp[i][j+1] | Backward both | dp[0][0] |
| LIS | dp[j] where j < i | Forward | max(dp) |
| Palindrome | dp[i+1][j-1] | By length OR i↓j→ | various |
| Stock Cooldown | dp[day+1], dp[day+2] | Backward | dp[0][0] |
| Coin Change II | dp[i+1][j], dp[i][j-coin] | i backward, j forward | dp[0][amount] |
| Distinct Subsequences | dp[i+1][j], dp[i+1][j+1] | Backward both | dp[0][0] |
