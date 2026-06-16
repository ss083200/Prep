# Google — Dynamic Programming (15 Problems)

---

## Problem 36: Word Break (LC #139) ⭐⭐⭐⭐⭐

**Frequency:** Top 10 at Google

### Problem
Given string and dictionary, determine if string can be segmented into dictionary words.

**Example:**
```
Input:  s = "leetcode", wordDict = ["leet","code"]
Output: true   ("leet" + "code")

Input:  s = "applepenapple", wordDict = ["apple","pen"]
Output: true   ("apple" + "pen" + "apple")
```

### Approach 1: Brute Force Recursion O(2^N)
> "Try every possible split. Exponential because we recompute the same substrings."
```cpp
bool wordBreak(string s, unordered_set<string>& dict, int start) {
    if (start == s.size()) return true;
    for (int end = start+1; end <= s.size(); end++)
        if (dict.count(s.substr(start, end-start)) && wordBreak(s, dict, end))
            return true;
    return false;
}
```

### Approach 2: Memoization O(N² × L)
```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    vector<int> memo(s.size(), -1);
    function<bool(int)> dp = [&](int start) -> bool {
        if (start == s.size()) return true;
        if (memo[start] != -1) return memo[start];
        for (int end = start+1; end <= s.size(); end++)
            if (dict.count(s.substr(start, end-start)) && dp(end))
                return memo[start] = 1;
        return memo[start] = 0;
    };
    return dp(0);
}
```

### Approach 3: Bottom-Up DP O(N² × L) ⭐
### Intuition
> "dp[i] = can s[0..i-1] be segmented? For each position i, check all possible last words: if dp[j] is true AND s[j..i-1] is in dictionary, then dp[i] = true."

```
╔══════════════════════════════════════════════════════════════╗
║  s = "leetcode", dict = ["leet", "code"]                    ║
║                                                              ║
║  dp[0] = true (empty string)                                ║
║  dp[1] = dp[0] && "l"∈dict? NO                            ║
║  dp[4] = dp[0] && "leet"∈dict? YES ✓                      ║
║  dp[8] = dp[4] && "code"∈dict? YES ✓                      ║
║                                                              ║
║  KEY: dp[i] answers "can I perfectly segment s[0..i-1]?"    ║
║  We try every possible split point j where dp[j]=true       ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    int n = s.size();
    vector<bool> dp(n + 1, false);
    dp[0] = true;
    
    for (int i = 1; i <= n; i++)
        for (int j = 0; j < i; j++)
            if (dp[j] && dict.count(s.substr(j, i - j))) { dp[i] = true; break; }
    
    return dp[n];
}
```

| Time | Space |
|------|-------|
| O(N² × L) | O(N) |

**Follow-up:** Word Break II (LC #140) — return ALL segmentations → Backtracking + memoization.

---

## Problem 37: Longest Increasing Subsequence (LC #300) ⭐⭐⭐⭐⭐

### All Approaches

**Approach 1: DP O(N²)**
> "dp[i] = length of LIS ending at index i."

```cpp
int lengthOfLIS(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, 1);
    int maxLen = 1;
    for (int i = 1; i < n; i++)
        for (int j = 0; j < i; j++)
            if (nums[j] < nums[i]) { dp[i] = max(dp[i], dp[j]+1); maxLen = max(maxLen, dp[i]); }
    return maxLen;
}
```

**Approach 2: Patience Sorting O(N log N)** ⭐
> "Maintain tails[] where tails[i] = smallest element that ends an IS of length i+1. Binary search to find where each new element goes."

```
╔══════════════════════════════════════════════════════════════╗
║  WHY it works:                                               ║
║  tails[] is always sorted! So binary search works.          ║
║                                                              ║
║  nums = [10, 9, 2, 5, 3, 7, 101, 18]                      ║
║                                                              ║
║  Process 10:  tails = [10]                                   ║
║  Process 9:   tails = [9]        (replace 10, smaller end)  ║
║  Process 2:   tails = [2]        (replace 9)                ║
║  Process 5:   tails = [2, 5]     (extend)                   ║
║  Process 3:   tails = [2, 3]     (replace 5 with 3)        ║
║  Process 7:   tails = [2, 3, 7]  (extend)                  ║
║  Process 101: tails = [2, 3, 7, 101] (extend)              ║
║  Process 18:  tails = [2, 3, 7, 18]  (replace 101)         ║
║                                                              ║
║  Answer = tails.size() = 4                                   ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
int lengthOfLIS(vector<int>& nums) {
    vector<int> tails;
    for (int num : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), num);
        if (it == tails.end()) tails.push_back(num);
        else *it = num;
    }
    return tails.size();
}
```

| Approach | Time | Space |
|----------|------|-------|
| DP | O(N²) | O(N) |
| Patience Sort | O(N log N) | O(N) ⭐ |

---

## Problem 38: Coin Change (LC #322) ⭐⭐⭐⭐

**Example:**
```
Input:  coins=[1,5,11], amount=15
Output: 3   (5+5+5 — NOT 11+1+1+1+1 — greedy fails!)

Input:  coins=[2], amount=3
Output: -1  (impossible)
```

### Approach 1: Brute Force Recursion O(S^N) — TLE
> "Try every coin at each step."
```cpp
int coinChange(vector<int>& coins, int rem) {
    if (rem < 0) return -1;
    if (rem == 0) return 0;
    int best = INT_MAX;
    for (int coin : coins) {
        int sub = coinChange(coins, rem - coin);
        if (sub != -1) best = min(best, sub + 1);
    }
    return best == INT_MAX ? -1 : best;
}
```

### Approach 2: Memoization (Top-Down DP) O(S×N)
```cpp
int coinChange(vector<int>& coins, int amount) {
    vector<int> memo(amount+1, INT_MAX);
    function<int(int)> dp = [&](int rem) -> int {
        if (rem < 0) return -1;
        if (rem == 0) return 0;
        if (memo[rem] != INT_MAX) return memo[rem];
        int best = -1;
        for (int coin : coins) {
            int sub = dp(rem - coin);
            if (sub != -1 && (best == -1 || sub+1 < best)) best = sub+1;
        }
        return memo[rem] = best;
    };
    return dp(amount);
}
```

### Approach 3: Bottom-Up DP O(S×N) ⭐
> "dp[amount] = minimum coins needed. For each amount a, try every coin: dp[a] = min(dp[a], dp[a-coin] + 1)."

```cpp
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, amount + 1);
    dp[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int coin : coins)
            if (coin <= a) dp[a] = min(dp[a], dp[a - coin] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}
```

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(S^N) | O(N) stack |
| Memoization | O(S×N) | O(S) |
| Bottom-Up DP | O(S×N) | O(S) ⭐ |

**Similar:** Coin Change II (# ways), Combination Sum IV

---

## Problem 39: Edit Distance (LC #72) ⭐⭐⭐⭐⭐

**Google LOVES this** — tests 2D DP understanding

**Example:**
```
Input:  word1="horse", word2="ros"
Output: 3
  horse → rorse (replace h→r)
  rorse → rose  (delete r)
  rose  → ros   (delete e)
```

### Approach 1: Brute Force Recursion O(3^(M+N))
> "At each position, try all 3 operations — exponential branches."
```cpp
int minDistance(string& w1, string& w2, int i, int j) {
    if (i == 0) return j;  // Insert all remaining chars of w2
    if (j == 0) return i;  // Delete all remaining chars of w1
    if (w1[i-1] == w2[j-1]) return minDistance(w1, w2, i-1, j-1);
    return 1 + min({minDistance(w1, w2, i-1, j-1),  // replace
                    minDistance(w1, w2, i-1, j),     // delete
                    minDistance(w1, w2, i, j-1)});   // insert
}
```

### Approach 2: Memoization O(M×N)
```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> memo(m+1, vector<int>(n+1, -1));
    function<int(int,int)> dp = [&](int i, int j) -> int {
        if (i == 0) return j;
        if (j == 0) return i;
        if (memo[i][j] != -1) return memo[i][j];
        if (word1[i-1] == word2[j-1]) return memo[i][j] = dp(i-1, j-1);
        return memo[i][j] = 1 + min({dp(i-1,j-1), dp(i-1,j), dp(i,j-1)});
    };
    return dp(m, n);
}
```

### Approach 3: Bottom-Up DP O(M×N) ⭐
### Intuition
> "dp[i][j] = min ops to convert word1[0..i-1] to word2[0..j-1]. If chars match: dp[i-1][j-1] (free). Else: min(insert, delete, replace)."

```
╔══════════════════════════════════════════════════════════════╗
║  Transitions:                                                ║
║  • chars match:   dp[i][j] = dp[i-1][j-1]                  ║
║  • insert:        dp[i][j] = dp[i][j-1] + 1               ║
║  • delete:        dp[i][j] = dp[i-1][j] + 1               ║
║  • replace:       dp[i][j] = dp[i-1][j-1] + 1             ║
║                                                              ║
║       ""  r  o  s                                           ║
║  ""    0  1  2  3                                           ║
║  h     1  1  2  3                                           ║
║  o     2  2  1  2                                           ║
║  r     3  2  2  2                                           ║
║  s     4  3  3  2  ← answer                                ║
║  e     5  4  4  3                                           ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> dp(m+1, vector<int>(n+1));
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++) {
            if (word1[i-1] == word2[j-1]) dp[i][j] = dp[i-1][j-1];
            else dp[i][j] = 1 + min({dp[i-1][j-1], dp[i-1][j], dp[i][j-1]});
        }
    return dp[m][n];
}
```

---

## Problem 40: Longest Common Subsequence (LC #1143) ⭐⭐⭐⭐

```cpp
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<vector<int>> dp(m+1, vector<int>(n+1, 0));
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            dp[i][j] = (text1[i-1] == text2[j-1]) ? dp[i-1][j-1]+1 : max(dp[i-1][j], dp[i][j-1]);
    return dp[m][n];
}
```

---

## Problem 41: Burst Balloons (LC #312) ⭐⭐⭐⭐⭐

### Intuition
> "TRICK: Think of which balloon to burst LAST in a range, not first. If k is burst LAST in range [i,j], coins = nums[i-1]×nums[k]×nums[j+1] + dp[i][k-1] + dp[k+1][j]. Left and right subproblems are INDEPENDENT."

```cpp
int maxCoins(vector<int>& nums) {
    int n = nums.size();
    nums.insert(nums.begin(), 1); nums.push_back(1);
    vector<vector<int>> dp(n+2, vector<int>(n+2, 0));
    
    for (int len = 1; len <= n; len++)
        for (int left = 1; left <= n - len + 1; left++) {
            int right = left + len - 1;
            for (int k = left; k <= right; k++)
                dp[left][right] = max(dp[left][right],
                    dp[left][k-1] + nums[left-1]*nums[k]*nums[right+1] + dp[k+1][right]);
        }
    return dp[1][n];
}
```

---

## Problem 42: Regular Expression Matching (LC #10) ⭐⭐⭐⭐⭐

**Classic Google problem**

### Intuition
> "dp[i][j] = does s[0..i-1] match p[0..j-1]? Key: '*' means zero or more of PREVIOUS char. Two choices: (1) zero occurrences: dp[i][j-2], (2) one+ occurrences: dp[i-1][j] if current char matches."

```cpp
bool isMatch(string s, string p) {
    int m = s.size(), n = p.size();
    vector<vector<bool>> dp(m+1, vector<bool>(n+1, false));
    dp[0][0] = true;
    
    for (int j = 2; j <= n; j++)  // Handle patterns like a*, a*b*, etc.
        if (p[j-1] == '*') dp[0][j] = dp[0][j-2];
    
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++) {
            if (p[j-1] == '*') {
                dp[i][j] = dp[i][j-2];  // Zero occurrences
                if (p[j-2] == '.' || p[j-2] == s[i-1])
                    dp[i][j] = dp[i][j] || dp[i-1][j];  // One+ occurrences
            } else {
                dp[i][j] = dp[i-1][j-1] && (p[j-1] == '.' || p[j-1] == s[i-1]);
            }
        }
    return dp[m][n];
}
```

---

## Problem 43: Decode Ways (LC #91) ⭐⭐⭐⭐

### Intuition
> "dp[i] = number of ways to decode s[0..i-1]. Either decode single digit (1-9) or two digits (10-26)."

```cpp
int numDecodings(string s) {
    if (s[0] == '0') return 0;
    int n = s.size();
    vector<int> dp(n + 1, 0);
    dp[0] = 1; dp[1] = 1;
    
    for (int i = 2; i <= n; i++) {
        if (s[i-1] != '0') dp[i] += dp[i-1];            // Single digit
        int two = stoi(s.substr(i-2, 2));
        if (two >= 10 && two <= 26) dp[i] += dp[i-2];    // Two digits
    }
    return dp[n];
}
```

---

## Problem 44: Unique Paths (LC #62) ⭐⭐⭐

```cpp
int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, 1));
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
    return dp[m-1][n-1];
}
```

---

## Problem 45: Jump Game (LC #55) ⭐⭐⭐

### Intuition
> "Greedy: track the farthest reachable index. If current index > farthest, we're stuck."

```cpp
bool canJump(vector<int>& nums) {
    int farthest = 0;
    for (int i = 0; i < nums.size(); i++) {
        if (i > farthest) return false;
        farthest = max(farthest, i + nums[i]);
    }
    return true;
}
```

---

## Problem 46: Maximum Product Subarray (LC #152) ⭐⭐⭐⭐

### Intuition
> "Negative × Negative = Positive! Track both MAX and MIN ending at each position. Current min might become max if multiplied by negative."

```cpp
int maxProduct(vector<int>& nums) {
    int maxProd = nums[0], minProd = nums[0], result = nums[0];
    for (int i = 1; i < nums.size(); i++) {
        if (nums[i] < 0) swap(maxProd, minProd);
        maxProd = max(nums[i], maxProd * nums[i]);
        minProd = min(nums[i], minProd * nums[i]);
        result = max(result, maxProd);
    }
    return result;
}
```

---

## Problem 47: Palindrome Partitioning II (LC #132) ⭐⭐⭐⭐

### Intuition
> "dp[i] = min cuts for s[0..i]. Expand palindromes around each center, updating dp values."

```cpp
int minCut(string s) {
    int n = s.size();
    vector<int> dp(n, 0);
    iota(dp.begin(), dp.end(), 0);  // dp[i] = i (max cuts)
    
    for (int mid = 0; mid < n; mid++) {
        // Odd length palindromes
        for (int lo = mid, hi = mid; lo >= 0 && hi < n && s[lo] == s[hi]; lo--, hi++)
            dp[hi] = (lo == 0) ? 0 : min(dp[hi], dp[lo-1] + 1);
        // Even length palindromes
        for (int lo = mid, hi = mid+1; lo >= 0 && hi < n && s[lo] == s[hi]; lo--, hi++)
            dp[hi] = (lo == 0) ? 0 : min(dp[hi], dp[lo-1] + 1);
    }
    return dp[n-1];
}
```

---

## Problem 48: Minimum Cost Tickets (LC #983) ⭐⭐⭐⭐

**Recently asked at Google**

### Intuition
> "dp[i] = min cost to cover all travel days up to day i. If day i is a travel day, choose min of 1-day/7-day/30-day pass bought at appropriate point."

```cpp
int mincostTickets(vector<int>& days, vector<int>& costs) {
    unordered_set<int> travelDays(days.begin(), days.end());
    int lastDay = days.back();
    vector<int> dp(lastDay + 1, 0);
    
    for (int i = 1; i <= lastDay; i++) {
        if (!travelDays.count(i)) { dp[i] = dp[i-1]; continue; }
        dp[i] = dp[i-1] + costs[0];  // 1-day pass
        dp[i] = min(dp[i], dp[max(0, i-7)] + costs[1]);   // 7-day pass
        dp[i] = min(dp[i], dp[max(0, i-30)] + costs[2]);  // 30-day pass
    }
    return dp[lastDay];
}
```

---

## Problem 49: Longest String Chain (LC #1048) ⭐⭐⭐⭐

### Intuition
> "Sort by length. dp[word] = longest chain ending at word. For each word, try removing each character → if predecessor exists, dp[word] = dp[predecessor] + 1."

```cpp
int longestStrChain(vector<string>& words) {
    sort(words.begin(), words.end(), [](auto& a, auto& b){ return a.size() < b.size(); });
    unordered_map<string, int> dp;
    int maxLen = 1;
    
    for (auto& word : words) {
        dp[word] = 1;
        for (int i = 0; i < word.size(); i++) {
            string pred = word.substr(0, i) + word.substr(i+1);
            if (dp.count(pred)) dp[word] = max(dp[word], dp[pred] + 1);
        }
        maxLen = max(maxLen, dp[word]);
    }
    return maxLen;
}
```

---

## Problem 50: Stone Game (LC #877) ⭐⭐⭐

### Intuition
> "Interval DP: dp[i][j] = max score difference (current player - opponent) for piles[i..j]. Take left: piles[i] - dp[i+1][j]. Take right: piles[j] - dp[i][j-1]."

```cpp
bool stoneGame(vector<int>& piles) {
    int n = piles.size();
    vector<vector<int>> dp(n, vector<int>(n, 0));
    for (int i = 0; i < n; i++) dp[i][i] = piles[i];
    
    for (int len = 2; len <= n; len++)
        for (int i = 0; i <= n - len; i++) {
            int j = i + len - 1;
            dp[i][j] = max(piles[i] - dp[i+1][j], piles[j] - dp[i][j-1]);
        }
    return dp[0][n-1] > 0;
}
```
