# 1D DP Examples: Recursion → Memoization → Tabulation

---

## Example 1: Coin Change (LC #322)

**Problem:** Given coins `[1,5,11]` and amount `15`, find minimum coins needed.

### Step 1 — Recursion: What are my choices?

At each amount, I **choose which coin to subtract**. Recurse on the remainder.

```
State: amount (single integer → 1D)
Choice: try each coin
Base: amount == 0 → return 0
      amount < 0  → return ∞ (impossible)
```

```cpp
// RECURSION — O(N^amount) — TLE
int solve(vector<int>& coins, int amount) {
    if (amount == 0) return 0;
    if (amount < 0) return INT_MAX;
    
    int minCoins = INT_MAX;
    for (int coin : coins) {
        int subResult = solve(coins, amount - coin);
        if (subResult != INT_MAX) {
            minCoins = min(minCoins, subResult + 1);
        }
    }
    return minCoins;
}
```

```mermaid
flowchart TD
    A["solve(15)"] --> B["solve(14)<br/>used coin 1"]
    A --> C["solve(10)<br/>used coin 5"]
    A --> D["solve(4)<br/>used coin 11"]
    C --> E["solve(9)"]
    C --> F["solve(5)"]
    F --> G["solve(4)"]
    F --> H["solve(0) ✓<br/>base case"]
    note["Massive overlap: solve(4) computed from many paths"]
```

### Step 2 — Memoization: Just add a cache

**What's the state?** Just `amount`. So cache is `memo[amount]`.

```cpp
// MEMOIZATION — O(amount × coins.size())
int solve(vector<int>& coins, int amount, vector<int>& memo) {
    if (amount == 0) return 0;
    if (amount < 0) return INT_MAX;
    if (memo[amount] != -1) return memo[amount];  // ← CHECK CACHE
    
    int minCoins = INT_MAX;
    for (int coin : coins) {
        int subResult = solve(coins, amount - coin, memo);
        if (subResult != INT_MAX) {
            minCoins = min(minCoins, subResult + 1);
        }
    }
    
    memo[amount] = minCoins;  // ← STORE IN CACHE
    return minCoins;
}
```

### Step 3 — Tabulation: Fill bottom-up

**Ask the 4 questions:**

1. **State variable?** → `amount` (just one → 1D table `dp[amount+1]`)
2. **Base case?** → `dp[0] = 0` (zero coins needed for amount 0)
3. **Dependencies?** → `dp[amt]` depends on `dp[amt - coin]` (smaller values)
   → **Loop FORWARD** from 1 to amount
4. **Final answer?** → `dp[amount]`

```cpp
// TABULATION — O(amount × coins.size())
int coinChange(vector<int>& coins, int amount) {
    // dp[i] = minimum coins needed to make amount i
    vector<int> dp(amount + 1, INT_MAX);
    
    // Base case: 0 coins needed for amount 0
    dp[0] = 0;
    
    // Fill forward: dp[amt] depends on dp[amt - coin] (smaller indices)
    for (int currentAmount = 1; currentAmount <= amount; currentAmount++) {
        for (int coin : coins) {
            int remaining = currentAmount - coin;
            if (remaining >= 0 && dp[remaining] != INT_MAX) {
                dp[currentAmount] = min(dp[currentAmount], dp[remaining] + 1);
            }
        }
    }
    
    return dp[amount] == INT_MAX ? -1 : dp[amount];
}
```

```
╔══════════════════════════════════════════════════════════════════════════╗
║  Dependency diagram for Coin Change (coins = [1, 5, 11]):              ║
║                                                                          ║
║  dp[0] = 0  (base case, pre-filled)                                    ║
║  dp[1] = dp[1-1] + 1 = dp[0] + 1 = 1                                  ║
║  dp[2] = dp[2-1] + 1 = dp[1] + 1 = 2                                  ║
║  dp[5] = min(dp[4]+1, dp[0]+1) = min(5, 1) = 1                        ║
║  dp[10] = min(dp[9]+1, dp[5]+1) = min(10, 2) = 2                      ║
║  dp[15] = min(dp[14]+1, dp[10]+1, dp[4]+1) = min(_, 3, 5) = 3        ║
║                                                                          ║
║  Arrow: dp[i] ← dp[i-coin]   (always looking LEFT / at smaller index) ║
║  → Fill LEFT to RIGHT (forward loop)                                    ║
╚══════════════════════════════════════════════════════════════════════════╝
```

---

## Example 2: House Robber (LC #198)

**Problem:** Rob houses along a street. Can't rob adjacent houses. Maximize money.

### Step 1 — Recursion

```
State: index i (which house am I deciding on?)
Choice: ROB house i (skip i+1) or SKIP house i (move to i+1)
Base: i >= n → return 0 (no more houses)
```

```cpp
// RECURSION — O(2^n)
int solve(vector<int>& nums, int i) {
    if (i >= nums.size()) return 0;  // no houses left
    
    int robThis = nums[i] + solve(nums, i + 2);   // rob i, skip i+1
    int skipThis = solve(nums, i + 1);             // skip i
    return max(robThis, skipThis);
}
```

```mermaid
flowchart TD
    A["solve(0)"] --> B["Rob house 0<br/>nums[0] + solve(2)"]
    A --> C["Skip house 0<br/>solve(1)"]
    B --> D["solve(2)"]
    C --> E["solve(1)"]
    E --> F["Rob house 1<br/>nums[1] + solve(3)"]
    E --> G["Skip house 1<br/>solve(2)"]
    note["solve(2) appears in both branches → overlap!"]
```

### Step 2 — Memoization

```cpp
// MEMOIZATION — O(n)
int solve(vector<int>& nums, int i, vector<int>& memo) {
    if (i >= nums.size()) return 0;
    if (memo[i] != -1) return memo[i];
    
    int robThis = nums[i] + solve(nums, i + 2, memo);
    int skipThis = solve(nums, i + 1, memo);
    
    memo[i] = max(robThis, skipThis);
    return memo[i];
}
```

### Step 3 — Tabulation

**4 Questions:**
1. **State?** → index `i` → 1D table
2. **Base case?** → `i >= n` returns 0 → `dp[n] = 0`, `dp[n+1] = 0` (out of bounds = 0)
3. **Dependencies?** → `dp[i]` depends on `dp[i+1]` and `dp[i+2]` (LARGER indices)
   → **Loop BACKWARD** from n-1 to 0
4. **Answer?** → `dp[0]` (starting from house 0)

```cpp
// TABULATION — O(n)
int rob(vector<int>& nums) {
    int n = nums.size();
    // dp[i] = max money robbing from house i to end
    vector<int> dp(n + 2, 0);  // +2 for base cases dp[n]=0, dp[n+1]=0
    
    // Base cases already set to 0 (houses beyond the array)
    
    // Fill backward: dp[i] depends on dp[i+1] and dp[i+2]
    for (int i = n - 1; i >= 0; i--) {
        int robThis = nums[i] + dp[i + 2];
        int skipThis = dp[i + 1];
        dp[i] = max(robThis, skipThis);
    }
    
    return dp[0];  // answer: max money starting from house 0
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  Houses: [2, 7, 9, 3, 1]                                             ║
║                                                                        ║
║  dp[5] = 0, dp[6] = 0  (base: no houses beyond array)               ║
║  dp[4] = max(1 + dp[6], dp[5]) = max(1, 0) = 1                      ║
║  dp[3] = max(3 + dp[5], dp[4]) = max(3, 1) = 3                      ║
║  dp[2] = max(9 + dp[4], dp[3]) = max(10, 3) = 10                    ║
║  dp[1] = max(7 + dp[3], dp[2]) = max(10, 10) = 10                   ║
║  dp[0] = max(2 + dp[2], dp[1]) = max(12, 10) = 12  ← ANSWER        ║
║                                                                        ║
║  Arrow: dp[i] → dp[i+1], dp[i+2] (looking RIGHT / larger index)     ║
║  → Fill RIGHT to LEFT (backward loop)                                 ║
╚════════════════════════════════════════════════════════════════════════╝
```

**Alternative: Forward tabulation** (different state definition)

You CAN also define `dp[i]` = max money robbing houses `0..i`:
- `dp[0] = nums[0]`
- `dp[1] = max(nums[0], nums[1])`
- `dp[i] = max(dp[i-1], dp[i-2] + nums[i])` → depends on **smaller** indices → loop **forward**

Both are correct! The dependency direction depends on **how you define your state**.

---

## Example 3: Decode Ways (LC #91)

**Problem:** String "226" can be decoded as "BZ" (2,26), "VF" (22,6), or "BBF" (2,2,6). Count total ways.

### Step 1 — Recursion

```
State: index i (current position in string)
Choice: Take 1 digit or 2 digits (if valid)
Base: i == n → return 1 (successfully decoded everything)
      s[i] == '0' → return 0 (invalid — no letter for 0)
```

```cpp
// RECURSION — O(2^n)
int solve(string& s, int i) {
    if (i == s.size()) return 1;         // decoded everything
    if (s[i] == '0') return 0;           // can't decode starting with '0'
    
    // Choice 1: take single digit (always valid if not '0')
    int ways = solve(s, i + 1);
    
    // Choice 2: take two digits (valid if 10-26)
    if (i + 1 < s.size()) {
        int twoDigit = (s[i] - '0') * 10 + (s[i + 1] - '0');
        if (twoDigit >= 10 && twoDigit <= 26) {
            ways += solve(s, i + 2);
        }
    }
    
    return ways;
}
```

### Step 2 — Memoization

```cpp
// MEMOIZATION — O(n)
int solve(string& s, int i, vector<int>& memo) {
    if (i == s.size()) return 1;
    if (s[i] == '0') return 0;
    if (memo[i] != -1) return memo[i];
    
    int ways = solve(s, i + 1, memo);
    
    if (i + 1 < s.size()) {
        int twoDigit = (s[i] - '0') * 10 + (s[i + 1] - '0');
        if (twoDigit >= 10 && twoDigit <= 26) {
            ways += solve(s, i + 2, memo);
        }
    }
    
    memo[i] = ways;
    return ways;
}
```

### Step 3 — Tabulation

**4 Questions:**
1. **State?** → index `i` → 1D table
2. **Base case?** → `i == n` returns 1 → `dp[n] = 1`
3. **Dependencies?** → `dp[i]` depends on `dp[i+1]` and `dp[i+2]` (LARGER)
   → **Loop BACKWARD** from n-1 to 0
4. **Answer?** → `dp[0]`

```cpp
// TABULATION — O(n)
int numDecodings(string s) {
    int n = s.size();
    // dp[i] = number of ways to decode s[i..n-1]
    vector<int> dp(n + 1, 0);
    
    // Base case: empty suffix has exactly one decoding (the empty decoding)
    dp[n] = 1;
    
    // Fill backward: dp[i] depends on dp[i+1] and dp[i+2]
    for (int i = n - 1; i >= 0; i--) {
        if (s[i] == '0') {
            dp[i] = 0;  // can't decode anything starting with '0'
            continue;
        }
        
        // Take single digit
        dp[i] = dp[i + 1];
        
        // Take two digits (if valid 10-26)
        if (i + 1 < n) {
            int twoDigit = (s[i] - '0') * 10 + (s[i + 1] - '0');
            if (twoDigit >= 10 && twoDigit <= 26) {
                dp[i] += dp[i + 2];
            }
        }
    }
    
    return dp[0];
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  String: "226"  (n = 3)                                              ║
║                                                                        ║
║  dp[3] = 1  (base case)                                              ║
║                                                                        ║
║  dp[2]: s[2]='6' (not '0')                                           ║
║    single digit: dp[3] = 1                                            ║
║    two digits: i+1=3 (out of bounds) → skip                          ║
║    dp[2] = 1                                                          ║
║                                                                        ║
║  dp[1]: s[1]='2' (not '0')                                           ║
║    single digit: dp[2] = 1                                            ║
║    two digits: "26" → 26 ≤ 26 ✓ → dp[3] = 1                         ║
║    dp[1] = 1 + 1 = 2                                                  ║
║                                                                        ║
║  dp[0]: s[0]='2' (not '0')                                           ║
║    single digit: dp[1] = 2                                            ║
║    two digits: "22" → 22 ≤ 26 ✓ → dp[2] = 1                         ║
║    dp[0] = 2 + 1 = 3  ← ANSWER                                       ║
║                                                                        ║
║  Decodings: "2,2,6"(BBF) | "2,26"(BZ) | "22,6"(VF) → 3 ways        ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Pattern Summary: 1D Problems

| Problem | State | Base | Depends On | Loop Direction | Answer |
|---------|-------|------|-----------|----------------|--------|
| Coin Change | amount | dp[0]=0 | dp[amt-coin] (smaller) | Forward | dp[amount] |
| House Robber | index i | dp[n]=dp[n+1]=0 | dp[i+1], dp[i+2] (larger) | Backward | dp[0] |
| Decode Ways | index i | dp[n]=1 | dp[i+1], dp[i+2] (larger) | Backward | dp[0] |
| Climbing Stairs | step i | dp[n]=1 | dp[i+1], dp[i+2] (larger) | Backward | dp[0] |
| Word Break | index i | dp[n]=true | dp[i+len] (larger) | Backward | dp[0] |
| LIS | index i | dp[i]=1 (each element alone) | dp[j] where j < i | Forward | max(dp) |

**Notice the pattern:** If recursion starts at index 0 and goes forward → tabulation fills backward. If recursion peels off from the front (amount - coin) → tabulation fills forward.
