# DP Master Problem Table — 1D and 2D Classification

> **How to use this table:** Find your problem, see its category, dimension, state definition, loop direction, and space optimization. Every problem here follows the same Recursion → Memo → Tabulation process.

---

## 1D DP Problems (15 Problems)

| # | Problem | Category | State | Dependencies | Loop | Space Opt | Link |
|---|---------|----------|-------|-------------|------|-----------|------|
| 1 | Climbing Stairs (LC 70) | Fibonacci/Linear | dp[i] = ways to reach step i | dp[i-1], dp[i-2] | Forward | O(1): 2 vars | [Pattern](../../Patterns/44_DP_Fibonacci_Linear.md) \| [Problem](../../Problems/Dynamic_Programming/Climbing_Stairs.md) |
| 2 | Min Cost Climbing Stairs (LC 746) | Fibonacci/Linear | dp[i] = min cost to reach step i | dp[i-1], dp[i-2] | Forward | O(1): 2 vars | [Problem](../../Problems/Dynamic_Programming/Min_Cost_Climbing.md) |
| 3 | House Robber (LC 198) | Fibonacci/Linear | dp[i] = max money from house i..end | dp[i+1], dp[i+2] | Backward | O(1): 2 vars | [Problem](../../Problems/Dynamic_Programming/House_Robber.md) |
| 4 | House Robber II (LC 213) | Fibonacci/Linear | Two passes: skip first or skip last | dp[i+1], dp[i+2] | Backward | O(1): 2 vars | [Problem](../../Problems/Dynamic_Programming/House_Robber_II.md) |
| 5 | Decode Ways (LC 91) | Fibonacci/Linear | dp[i] = ways to decode s[i..end] | dp[i+1], dp[i+2] | Backward | O(1): 2 vars | [Problem](../../Problems/Dynamic_Programming/Decode_Ways.md) |
| 6 | Coin Change (LC 322) | Unbounded Knapsack | dp[amt] = min coins for amount | dp[amt - coin] | Forward | Already 1D | [Pattern](../../Patterns/46_DP_Unbounded_Knapsack.md) \| [Problem](../../Problems/Dynamic_Programming/Coin_Change.md) |
| 7 | Word Break (LC 139) | Substring/Partition | dp[i] = can break s[0..i-1] | dp[j] for j < i | Forward | Already 1D | [Problem](../../Problems/Dynamic_Programming/Word_Break.md) |
| 8 | Longest Increasing Subsequence (LC 300) | LIS | dp[i] = LIS ending at index i | dp[j] for all j < i | Forward | Can't reduce (needs all prev) | [Pattern](../../Patterns/48_DP_LIS.md) \| [Problem](../../Problems/Dynamic_Programming/LIS.md) |
| 9 | Maximum Subarray (LC 53) | Kadane's | dp[i] = max sum ending at i | dp[i-1] | Forward | O(1): 1 var | [Pattern](../../Patterns/07_Kadanes_Subarray.md) \| [Problem](../../Problems/Dynamic_Programming/Maximum_Subarray_DP.md) |
| 10 | Maximum Product Subarray (LC 152) | Kadane's variant | (maxEnd[i], minEnd[i]) | prev max, prev min | Forward | O(1): 2 vars | [Problem](../../Problems/Arrays_Strings/Subarray_Sum_Kadanes.md) |
| 11 | Longest Palindromic Substring (LC 5) | Expand/Interval | dp[i][j] OR expand from center | dp[i+1][j-1] | By length / O(1) expand | O(1) with expand | [Problem](../../Problems/Dynamic_Programming/Longest_Palindromic_Substring.md) |
| 12 | Palindromic Substrings (LC 647) | Expand/Interval | dp[i][j] = is palindrome? | dp[i+1][j-1] | By length | O(n) with expand trick | [Pattern](../../Patterns/40_Manacher_Palindromes.md) |
| 13 | Rod Cutting | Unbounded Knapsack | dp[len] = max profit for rod of length | dp[len - cut] | Forward | Already 1D | [Problem](../../Problems/Dynamic_Programming/Rod_Cutting.md) |
| 14 | Partition Equal Subset Sum (LC 416) | 0/1 Knapsack | dp[target] = achievable? | dp[target - num] | **Backward** inner | Already 1D (from 2D) | [Pattern](../../Patterns/45_DP_01_Knapsack.md) \| [Problem](../../Problems/Dynamic_Programming/Partition_Equal_Subset.md) |
| 15 | Longest String Chain (LC 1048) | LIS variant | dp[word] = longest chain ending here | dp[predecessor] | Forward (sorted by length) | HashMap (can't reduce) | [Problem](../../Problems/Dynamic_Programming/Longest_String_Chain.md) |

---

## 2D DP Problems (30 Problems)

### Category A: Two Strings / Sequences (10 problems)

| # | Problem | Subcategory | State (i, j) | Dependencies | Loop | Space Opt | Link |
|---|---------|-------------|--------------|-------------|------|-----------|------|
| 1 | Longest Common Subsequence (LC 1143) | LCS | dp[i][j] = LCS of s1[i:], s2[j:] | dp[i+1][j+1], dp[i+1][j], dp[i][j+1] | Backward both | O(min(m,n)): 1 row + diag var | [Pattern](../../Patterns/47_DP_LCS_Variants.md) \| [Problem](../../Problems/Dynamic_Programming/LCS.md) |
| 2 | Edit Distance (LC 72) | String Transform | dp[i][j] = ops to convert w1[i:] to w2[j:] | dp[i+1][j+1], dp[i+1][j], dp[i][j+1] | Backward both | O(n): 2 rows | [Problem](../../Problems/Dynamic_Programming/Edit_Distance.md) |
| 3 | Distinct Subsequences (LC 115) | Subsequence Count | dp[i][j] = ways s[i:] has t[j:] as subseq | dp[i+1][j+1], dp[i+1][j] | Backward both | O(n): 1 row | [Problem](../../Problems/Dynamic_Programming/Distinct_Subsequences.md) |
| 4 | Interleaving String (LC 97) | Two-sequence merge | dp[i][j] = can interleave s1[i:], s2[j:] to form s3[i+j:] | dp[i+1][j], dp[i][j+1] | Backward both | O(n): 1 row | — |
| 5 | Regular Expression Matching (LC 10) | Pattern Match | dp[i][j] = does s[i:] match p[j:]? | dp[i+1][j+1], dp[i][j+2], dp[i+1][j] | Backward both | O(n): 1 row | [Problem](../../Problems/Dynamic_Programming/Regex_Matching.md) |
| 6 | Wildcard Matching (LC 44) | Pattern Match | dp[i][j] = does s[i:] match p[j:]? | dp[i+1][j+1], dp[i+1][j], dp[i][j+1] | Backward both | O(n): 1 row | [Problem](../../Problems/Dynamic_Programming/Wildcard_Matching.md) |
| 7 | Shortest Common Supersequence (LC 1092) | LCS variant | dp[i][j] = length of SCS of s1[i:], s2[j:] | dp[i+1][j+1], dp[i+1][j], dp[i][j+1] | Backward both | **Cannot** (need full table for reconstruction) | — |
| 8 | Minimum ASCII Delete Sum (LC 712) | LCS variant | dp[i][j] = min delete cost for s1[i:], s2[j:] | dp[i+1][j+1], dp[i+1][j], dp[i][j+1] | Backward both | O(n): 1 row | — |
| 9 | Longest Palindromic Subsequence (LC 516) | LCS on reversed | dp[i][j] = LPS of s[i..j] | dp[i+1][j-1], dp[i+1][j], dp[i][j-1] | By length or i↓j→ | O(n): 1 row | [Pattern](../../Patterns/47_DP_LCS_Variants.md) |
| 10 | Max Dot Product of Two Subseq (LC 1458) | Two-sequence | dp[i][j] = max dot product using s1[i:], s2[j:] | dp[i+1][j+1], dp[i+1][j], dp[i][j+1] | Backward both | O(n): 1 row | — |

### Category B: Knapsack Variants (7 problems)

| # | Problem | Subcategory | State (i, j) | Dependencies | Loop | Space Opt | Link |
|---|---------|-------------|--------------|-------------|------|-----------|------|
| 11 | Coin Change II (LC 518) | Unbounded Knapsack | dp[coinIdx][amount] | dp[i+1][j], dp[i][j-coin] | i↓, j→ | O(amount): 1 row, **forward** inner | [Problem](../../Problems/Dynamic_Programming/Coin_Change_II.md) |
| 12 | Target Sum (LC 494) | 0/1 Knapsack | dp[index][sum+offset] | dp[i+1][sum±num] | i↓ | O(totalSum): 1 row, **backward** inner | [Problem](../../Problems/Dynamic_Programming/Target_Sum.md) |
| 13 | 0/1 Knapsack | 0/1 Knapsack | dp[i][weight] | dp[i-1][w], dp[i-1][w-wt] | i→ | O(W): 1 row, **backward** inner | [Pattern](../../Patterns/45_DP_01_Knapsack.md) \| [Problem](../../Problems/Dynamic_Programming/Knapsack_01.md) |
| 14 | Unbounded Knapsack | Unbounded | dp[i][weight] | dp[i-1][w], dp[i][w-wt] | i→ | O(W): 1 row, **forward** inner | [Pattern](../../Patterns/46_DP_Unbounded_Knapsack.md) |
| 15 | Ones and Zeroes (LC 474) | Multi-dim Knapsack | dp[i][zeros][ones] | dp[i-1][z][o], dp[i-1][z-z_i][o-o_i] | i→ | O(m×n): 2D, backward both inner | — |
| 16 | Profitable Schemes (LC 879) | Bounded Knapsack | dp[i][members][profit] | dp[i-1][m][p] variants | i→ | O(n×minProfit): backward inner | — |
| 17 | Last Stone Weight II (LC 1049) | 0/1 Knapsack | dp[i][sum] = achievable? | dp[i-1][sum±stone] | i→ | O(totalSum): 1 row, backward | — |

### Category C: Grid / Path Problems (6 problems)

| # | Problem | Subcategory | State (i, j) | Dependencies | Loop | Space Opt | Link |
|---|---------|-------------|--------------|-------------|------|-----------|------|
| 18 | Unique Paths (LC 62) | Grid Count | dp[r][c] = ways to reach (r,c) | dp[r-1][c], dp[r][c-1] | Forward both | O(n): 1 row | [Pattern](../../Patterns/50_DP_Grid_Matrix.md) \| [Problem](../../Problems/Dynamic_Programming/Unique_Paths.md) |
| 19 | Minimum Path Sum (LC 64) | Grid Min | dp[r][c] = min cost to (r,c) | dp[r-1][c], dp[r][c-1] | Forward both | O(n): 1 row | [Problem](../../Problems/Dynamic_Programming/Minimum_Path_Sum.md) |
| 20 | Cherry Pickup (LC 741) | Grid two-path | dp[r][c1][c2] = max cherries | prev row combos | Forward | O(n²): prev layer only | [Problem](../../Problems/Dynamic_Programming/Cherry_Pickup.md) |
| 21 | Longest Increasing Path (LC 329) | Grid DFS+Memo | memo[r][c] = longest path from (r,c) | memo of 4 neighbors | N/A (DFS) | **Cannot** (need all cells) | — |
| 22 | Dungeon Game (LC 174) | Grid backward | dp[r][c] = min HP at (r,c) | dp[r+1][c], dp[r][c+1] | Backward both | O(n): 1 row | — |
| 23 | Maximal Square (LC 221) | Grid construction | dp[r][c] = largest square ending at (r,c) | dp[r-1][c], dp[r][c-1], dp[r-1][c-1] | Forward both | O(n): 1 row + diag var | — |

### Category D: Interval DP (4 problems)

| # | Problem | Subcategory | State (i, j) | Dependencies | Loop | Space Opt | Link |
|---|---------|-------------|--------------|-------------|------|-----------|------|
| 24 | Burst Balloons (LC 312) | Interval split | dp[i][j] = max coins bursting i..j | dp[i][k], dp[k][j] for i<k<j | By length | **Cannot** (arbitrary subintervals) | [Pattern](../../Patterns/51_DP_Interval.md) \| [Problem](../../Problems/Dynamic_Programming/Burst_Balloons.md) |
| 25 | Matrix Chain Multiplication | Interval split | dp[i][j] = min ops to multiply i..j | dp[i][k], dp[k+1][j] | By length | **Cannot** | [Problem](../../Problems/Dynamic_Programming/MCM.md) |
| 26 | Minimum Cost to Cut a Stick (LC 1547) | Interval split | dp[i][j] = min cost to make all cuts in [i,j] | dp[i][k], dp[k][j] | By length | **Cannot** | [Problem](../../Problems/Dynamic_Programming/Min_Cost_Cut_Stick.md) |
| 27 | Palindrome Partitioning II (LC 132) | Interval + 1D | dp[i] = min cuts for s[0..i] + isPalin[i][j] | dp[j] + isPalin check | Forward | isPalin can't reduce, dp is 1D | [Problem](../../Problems/Dynamic_Programming/Palindrome_Partitioning.md) |

### Category E: State Machine DP (4 problems)

| # | Problem | Subcategory | State | Dependencies | Loop | Space Opt | Link |
|---|---------|-------------|-------|-------------|------|-----------|------|
| 28 | Best Time Buy/Sell Cooldown (LC 309) | Stock machine | dp[day][holding] | dp[day+1][0/1], dp[day+2][0] | Backward | O(1): 3 vars | [Pattern](../../Patterns/49_DP_Stock_Problems.md) \| [Problem](../../Problems/Dynamic_Programming/Stock_Buy_Sell.md) |
| 29 | Best Time Buy/Sell k Transactions (LC 188) | Stock machine | dp[day][txns][holding] | dp[day+1] layer | Backward | O(k): per-txn vars | [Pattern](../../Patterns/49_DP_Stock_Problems.md) |
| 30 | Best Time Buy/Sell with Fee (LC 714) | Stock machine | dp[day][holding] | dp[day-1][0/1] | Forward | O(1): 2 vars | [Pattern](../../Patterns/49_DP_Stock_Problems.md) |
| 31 | Paint House (LC 256) | Coloring machine | dp[house][color] | dp[prev_house][other_colors] | Forward | O(1): k vars (k=3 colors) | — |

### Category F: Bitmask DP (2 problems)

| # | Problem | Subcategory | State | Dependencies | Loop | Space Opt | Link |
|---|---------|-------------|-------|-------------|------|-----------|------|
| 32 | Shortest Path Visiting All Nodes (LC 847) | BFS + bitmask | dp[mask][node] | dp[prev_mask][prev_node] | BFS layers | Usually can't reduce | [Pattern](../../Patterns/52_DP_Bitmask.md) |
| 33 | Partition to K Equal Sum Subsets (LC 698) | Subset bitmask | dp[mask] = can partition used items? | dp[mask ^ bit] | Mask ascending | Already 1D on mask | [Pattern](../../Patterns/52_DP_Bitmask.md) |

---

## Category Definitions

| Category | What It Means | Signature Pattern |
|----------|--------------|-------------------|
| **Fibonacci/Linear** | Each state depends on fixed number of previous states | dp[i] = f(dp[i-1], dp[i-2]) |
| **Kadane's** | Max/min subarray ending at position | dp[i] = max(nums[i], dp[i-1] + nums[i]) |
| **0/1 Knapsack** | Each item used at most once, choose include/exclude | Inner loop **backward** for 1D |
| **Unbounded Knapsack** | Items reusable, unlimited supply | Inner loop **forward** for 1D |
| **LCS/Two-Sequence** | Two strings compared char-by-char | dp[i][j], backward both, O(n) space |
| **Pattern Matching** | String vs pattern with wildcards/regex | dp[i][j], complex transitions with * |
| **Grid/Path** | Move on 2D grid (right/down) | dp[r][c], forward, O(n) space |
| **Interval** | Subproblem defined by range [i,j] | Fill by length, usually **can't** space-optimize |
| **State Machine** | Multiple states per position (holding/not, colors) | Small extra dim (2-3 values) → O(1) |
| **Bitmask** | Track subset of items visited/used | dp[mask], 2^n states |

---

## Quick Lookup: Space Optimization by Category

| Category | Can Optimize? | From → To | How |
|----------|:---:|---|---|
| Fibonacci/Linear | ✅ | O(n) → O(1) | Keep 2-3 variables |
| Kadane's | ✅ | O(n) → O(1) | Single running variable |
| 0/1 Knapsack | ✅ | O(n×W) → O(W) | 1D backward inner loop |
| Unbounded Knapsack | ✅ | O(n×W) → O(W) | 1D forward inner loop |
| LCS / Two-Sequence | ✅ | O(m×n) → O(min(m,n)) | 1 row + diagonal variable |
| Pattern Matching | ✅ | O(m×n) → O(n) | 1 row (same as LCS) |
| Grid / Path | ✅ | O(m×n) → O(n) | 1 row (process row by row) |
| Interval | ❌ | O(n²) stays O(n²) | Needs arbitrary [i,j] access |
| State Machine | ✅ | O(n×k) → O(k) | k variables (k usually tiny) |
| Bitmask | ❌ | O(2^n) stays O(2^n) | Need all mask states accessible |

---

## Difficulty Progression (Study Order)

### Level 1 — Start Here
1. Climbing Stairs → House Robber → Decode Ways (Fibonacci/Linear)
2. Coin Change → Rod Cutting (Unbounded 1D)
3. Unique Paths → Minimum Path Sum (Grid basics)

### Level 2 — Core Patterns
4. Partition Equal Subset Sum → Target Sum (0/1 Knapsack)
5. LCS → Edit Distance → Distinct Subsequences (Two-sequence)
6. Stock Buy/Sell series (State machine)

### Level 3 — Advanced
7. Coin Change II → Ones and Zeroes (Multi-dim knapsack)
8. Interleaving String → Regex Matching → Wildcard (Pattern matching)
9. Burst Balloons → MCM → Min Cost Cut Stick (Interval)

### Level 4 — Expert
10. Cherry Pickup (Multi-path grid)
11. Bitmask DP problems
12. Digit DP, SOS DP
