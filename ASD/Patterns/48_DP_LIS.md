# 48 — DP: Longest Increasing Subsequence (LIS)

> **Recognize me when:** you must find the **longest subsequence that is increasing** (or a value tied to it) — LIS length, number of LIS, longest bitonic, Russian-doll envelopes, max chain of pairs, "minimum deletions to sort." There's an easy O(N²) DP and a slick O(N log N) patience-sorting / binary-search method.

---

## The Idea

`dp[i]` = length of the longest increasing subsequence **ending at index `i`**. Each element extends the best smaller-valued predecessor. The answer is the max over all `dp[i]`.

```mermaid
flowchart LR
    note["dp[i] = 1 + max(dp[j]) over j < i with nums[j] < nums[i].<br/>Answer = max dp[i]. O(N²) naively; O(N log N) with the 'tails' trick."]
```

---

## O(N²) DP — Clear & General

```cpp
int lengthOfLIS_n2(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, 1);                          // each element alone = length 1
    int best = 1;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < i; j++)
            if (nums[j] < nums[i])                 // can extend
                dp[i] = max(dp[i], dp[j] + 1);
        best = max(best, dp[i]);
    }
    return best;
}
```

> **Use the O(N²) form when you need the structure** — counting LIS, reconstructing the actual subsequence, or 2-D constraints. It's easier to augment than the binary-search version.

---

## O(N log N) — Patience / Tails + Binary Search (LC #300)

Maintain `tails`, where `tails[k]` = smallest possible tail of an increasing subsequence of length `k+1`. For each number, binary-search the first tail `≥` it and replace it (or append).

```cpp
int lengthOfLIS(vector<int>& nums) {
    vector<int> tails;                             // tails[k]: best tail for length k+1
    for (int x : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), x);  // first ≥ x
        if (it == tails.end()) tails.push_back(x);  // x extends the longest run
        else *it = x;                               // keep tails as small as possible
    }
    return tails.size();                            // length only (not the LIS itself)
}
```

```mermaid
flowchart TD
    A["for each x"] --> B["binary search first tail ≥ x"]
    B --> C{"found?"}
    C -->|no| D["append x (LIS got longer)"]
    C -->|yes| E["replace that tail with x (keep tails minimal)"]
    note["tails is always sorted. Its length = LIS length. tails is NOT the actual subsequence."]
```

> **`tails` is not the LIS.** It tracks the smallest achievable tail per length so future numbers have the best chance to extend. Use `lower_bound` for strictly increasing; use `upper_bound` for non-decreasing (allowing equal values).

---

## Worked Example — Russian Doll Envelopes (LC #354)

Sort by width ascending, and **height descending within equal widths**, then run LIS on heights. The descending-height tie-break prevents two equal widths from both being "nested."

```cpp
int maxEnvelopes(vector<vector<int>>& envelopes) {
    // Sort by width ascending; for equal widths, sort height DESCENDING
    // (prevents two equal-width envelopes from both being "nested")
    sort(envelopes.begin(), envelopes.end(), [](auto& a, auto& b) {
        return a[0] != b[0] ? a[0] < b[0] : a[1] > b[1];
    });

    // Now run LIS on heights only
    vector<int> tails;
    for (auto& envelope : envelopes) {
        int height = envelope[1];
        auto it = lower_bound(tails.begin(), tails.end(), height);
        if (it == tails.end()) {
            tails.push_back(height);  // extends the longest increasing run
        } else {
            *it = height;  // keep tails minimal for future extensions
        }
    }

    return tails.size();
}
```

```mermaid
flowchart LR
    note["Sorting widths ↑ reduces 2-D nesting to 1-D LIS on heights.<br/>Equal widths sorted by height ↓ so they can't chain together."]
```

---

## The LIS Family

| Problem | Twist on LIS |
|---|---|
| Longest Increasing Subsequence (#300) | base |
| Number of LIS (#673) | track count alongside length (O(N²)) |
| Longest Bitonic Subsequence | LIS from left + LIS from right |
| Maximum Length of Pair Chain (#646) | sort + greedy/LIS |
| Russian Doll Envelopes (#354) | 2-D → sort + LIS |
| Min deletions to make sorted | `n − LIS` |
| Longest Arithmetic Subsequence (#1027) | `dp[i][diff]` hashmap |

---

## Recognition Signals

- "Longest increasing / non-decreasing subsequence" (or a value derived from it).
- "Maximum chain / nesting" of intervals, pairs, or envelopes (sort → LIS).
- "Number of longest increasing subsequences."
- "Minimum deletions/insertions to make an array sorted" (`n − LIS`).
- "Bitonic" (increase then decrease) sequences.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Longest Increasing Subsequence (LC #300) | Medium | Base, O(N log N) |
| Number of Longest Increasing Subsequence (LC #673) | Medium | Count + length |
| Maximum Length of Pair Chain (LC #646) | Medium | Sort + LIS/greedy |
| Russian Doll Envelopes (LC #354) | Hard | 2-D → LIS |
| Longest Arithmetic Subsequence (LC #1027) | Medium | dp over differences |
| Longest Bitonic Subsequence (GFG) | Medium | Two-direction LIS |

---

## Related Files
- Patterns: [LCS Variants](47_DP_LCS_Variants.md), [Binary Search](03_Binary_Search.md), [Greedy: Interval Scheduling](35_Greedy_Interval_Scheduling.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md), [Sorting Algorithms](../Concepts/Sorting_Algorithms.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)
