# 02 — Sliding Window

## Problems Using This Pattern

| # | Problem | Difficulty | Key Variant | Link |
|---|---------|-----------|-------------|------|
| 1 | Maximum Average Subarray I | Easy | Fixed window (size k) | [LC #643](https://leetcode.com/problems/maximum-average-subarray-i/) |
| 2 | Best Time to Buy/Sell Stock | Easy | Min-so-far tracking | [LC #121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) |
| 3 | Minimum Size Subarray Sum | Medium | Variable window (shrink when sum ≥ target) | [LC #209](https://leetcode.com/problems/minimum-size-subarray-sum/) |
| 4 | Longest Substring Without Repeating | Medium | Variable window + HashSet/freq | [LC #3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) |
| 5 | Longest Repeating Character Replacement | Medium | Variable window + max freq trick | [LC #424](https://leetcode.com/problems/longest-repeating-character-replacement/) |
| 6 | Permutation in String | Medium | Fixed window + freq match | [LC #567](https://leetcode.com/problems/permutation-in-string/) |
| 7 | Fruit Into Baskets | Medium | At-most-2-distinct | [LC #904](https://leetcode.com/problems/fruit-into-baskets/) |
| 8 | Longest Substring with At Most K Distinct | Medium | At-most-K-distinct | [LC #340](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/) |
| 9 | Count Number of Nice Subarrays | Medium | atMost(k) - atMost(k-1) | [LC #1248](https://leetcode.com/problems/count-number-of-nice-subarrays/) |
| 10 | Max Consecutive Ones III | Medium | Flip at most k zeros | [LC #1004](https://leetcode.com/problems/max-consecutive-ones-iii/) |
| 11 | Minimum Window Substring | Hard | Variable + need/formed | [LC #76](https://leetcode.com/problems/minimum-window-substring/) |
| 12 | Subarrays with K Different Integers | Hard | atMost(K) - atMost(K-1) | [LC #992](https://leetcode.com/problems/subarrays-with-k-different-integers/) |
| 13 | Sliding Window Maximum | Hard | Monotonic deque + fixed window | [LC #239](https://leetcode.com/problems/sliding-window-maximum/) |
| 14 | Substring with Concatenation of All Words | Hard | Fixed window of word-length blocks | [LC #30](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) |

---

## When to Recognize This Pattern

> **Use Sliding Window when:** you need the best/longest/shortest **contiguous subarray or substring** satisfying a constraint (sum, distinct chars, at most K of something). Brute force checks all O(n²) windows; sliding window does it in O(n) by reusing work as the window slides.

### Recognition Signals
- "Longest/shortest/maximum/minimum **contiguous** subarray/substring"
- "Subarray of size exactly k" → **fixed window**
- "At most / at least K distinct / sum ≤ target" → **variable window**
- "Count subarrays where..." → often `atMost(K) − atMost(K−1)` trick
- **⚠️ Negative numbers + sum constraint → variable window BREAKS** — use prefix sum + hashmap instead

---

## Core Concept

Keep a window `[left, right]`. **Expand** `right` to include new elements; **shrink** `left` when the window violates the constraint. Each index enters and leaves the window at most once → O(n) total.

```
╔═══════════════════════════════════════════════════════════════════╗
║  THE SLIDING WINDOW MENTAL MODEL                                  ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Array: [2, 1, 5, 1, 3, 2, 8, 4, 7]                             ║
║                                                                   ║
║  Window: ────────[  valid  ]──────── → expand right               ║
║               left↑        ↑right                                 ║
║                                                                   ║
║  When constraint BREAKS:                                          ║
║                                                                   ║
║          ──────[  INVALID!  ]─────── → shrink left                ║
║            left++↑            ↑right                              ║
║                                                                   ║
║  After shrinking back to valid:                                   ║
║                                                                   ║
║            ──────[  valid  ]──────── → record answer, expand      ║
║                 left↑      ↑right                                 ║
║                                                                   ║
║  KEY INVARIANT: After the inner while/if, window is ALWAYS valid. ║
║  Record the answer AFTER restoring validity.                      ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## The Two Flavors

### Flavor 1: Fixed Window (Size K)

**Use when:** problem says "subarray of exact size k" or "sliding window of size k".

```
Window slides one position at a time, maintaining exactly k elements:

  [a, b, c, d, e, f, g]   k = 3
   └──┘                    window = [a,b,c], process
      └──┘                 window = [b,c,d], process
         └──┘              window = [c,d,e], process
            └──┘           ...
```

**Template:**
```cpp
// Maximum sum of any subarray of size k
int maxSumK(vector<int>& a, int k) {
    int sum = 0, best = INT_MIN;
    for (int r = 0; r < (int)a.size(); r++) {
        sum += a[r];                      // Add rightmost element
        if (r >= k - 1) {                 // Window is now full (size k)
            best = max(best, sum);        // Process the window
            sum -= a[r - k + 1];          // Remove leftmost to slide
        }
    }
    return best;
}
```

### Flavor 2: Variable Window (Dynamic Size)

**Use when:** "longest/shortest subarray/substring with constraint X".

The window grows/shrinks based on validity:
- **Longest valid window:** expand always, shrink only when invalid
- **Shortest valid window:** expand until valid, then shrink while still valid

```
╔════════════════════════════════════════════════════════════════╗
║  DECISION DIAGRAM: Which shrink strategy?                      ║
╠════════════════════════════════════════════════════════════════╣
║                                                                ║
║  "LONGEST subarray/substring where..." →                       ║
║     Expand right always.                                       ║
║     While INVALID → shrink left.                               ║
║     Record answer AFTER shrinking (window is valid now).       ║
║                                                                ║
║  "SHORTEST subarray/substring where..." →                      ║
║     Expand right until VALID.                                  ║
║     While VALID → record answer, then shrink left.            ║
║                                                                ║
║  "COUNT subarrays where..." →                                  ║
║     Usually: atMost(K) - atMost(K-1)                           ║
║     Or: each valid window [l,r] contributes (r-l+1) subarrays ║
║                                                                ║
╚════════════════════════════════════════════════════════════════╝
```

**Template — Longest valid window:**
```cpp
// Longest substring with at most K distinct characters
int longestKDistinct(string& s, int k) {
    unordered_map<char,int> freq;        // Character frequencies in window
    int left = 0, best = 0;
    
    for (int right = 0; right < (int)s.size(); right++) {
        freq[s[right]]++;                // EXPAND: add s[right] to window
        
        while ((int)freq.size() > k) {   // INVALID: too many distinct chars
            if (--freq[s[left]] == 0)    // SHRINK: remove s[left]
                freq.erase(s[left]);
            left++;
        }
        
        // Window [left, right] is now VALID
        best = max(best, right - left + 1);  // Record answer
    }
    return best;
}
```

**Template — Shortest valid window (e.g., minimum sum ≥ target):**
```cpp
// Minimum length subarray with sum >= target
int minSubArrayLen(int target, vector<int>& nums) {
    int left = 0, sum = 0, best = INT_MAX;
    
    for (int right = 0; right < (int)nums.size(); right++) {
        sum += nums[right];              // EXPAND
        
        while (sum >= target) {          // VALID → try to shrink for shorter
            best = min(best, right - left + 1);  // Record answer
            sum -= nums[left++];         // SHRINK
        }
    }
    return best == INT_MAX ? 0 : best;
}
```

---

## Advanced Technique: The "atMost" Trick

**Problem:** Count subarrays with **exactly K** distinct characters (or exactly K odd numbers, etc.)

**Direct approach is hard.** But: `exactly(K) = atMost(K) - atMost(K-1)`

```
╔════════════════════════════════════════════════════════════════╗
║  THE atMost(K) - atMost(K-1) DECOMPOSITION                    ║
╠════════════════════════════════════════════════════════════════╣
║                                                                ║
║  atMost(K) counts ALL subarrays with ≤K distinct:             ║
║    - Subarrays with 0 distinct                                 ║
║    - Subarrays with 1 distinct                                 ║
║    - Subarrays with 2 distinct                                 ║
║    - ...                                                       ║
║    - Subarrays with K distinct                                 ║
║                                                                ║
║  atMost(K-1) counts ALL subarrays with ≤(K-1) distinct:       ║
║    - Subarrays with 0 distinct                                 ║
║    - ...                                                       ║
║    - Subarrays with K-1 distinct                               ║
║                                                                ║
║  Difference = subarrays with EXACTLY K distinct! ✓             ║
║                                                                ║
║  Template for atMost(K):                                       ║
║    int count = 0;                                              ║
║    for (right in range) {                                      ║
║        expand;                                                 ║
║        while (distinct > K) shrink left;                       ║
║        count += (right - left + 1);  // all subarrays ending  ║
║    }                                    // at right with ≤K    ║
║                                                                ║
╚════════════════════════════════════════════════════════════════╝
```

```cpp
// Count subarrays with exactly K distinct integers
int subarraysWithKDistinct(vector<int>& nums, int k) {
    return atMost(nums, k) - atMost(nums, k - 1);
}

int atMost(vector<int>& nums, int k) {
    unordered_map<int,int> freq;
    int left = 0, count = 0;
    for (int right = 0; right < (int)nums.size(); right++) {
        if (++freq[nums[right]] == 1) k--;    // New distinct element
        while (k < 0) {                        // Too many distinct
            if (--freq[nums[left]] == 0) k++;  // Lost a distinct element
            left++;
        }
        count += right - left + 1;  // All subarrays [left..right], [left+1..right], ...
    }
    return count;
}
```

---

## Advanced Technique: Frequency Match (Anagram/Permutation Window)

**Problem:** Check if any window of size `t.length()` in `s` is a permutation of `t`.

Maintain frequency arrays for both `t` and the current window. Track how many characters are "matched" (have the same frequency in window as in t). When all matched → found!

```cpp
// Permutation in String (LC #567)
bool checkInclusion(string t, string s) {
    int n = s.size(), m = t.size();
    if (m > n) return false;
    
    vector<int> need(26, 0), have(26, 0);
    for (char c : t) need[c - 'a']++;
    
    int matched = 0;  // How many of the 26 chars have matching freq
    for (int i = 0; i < 26; i++) if (need[i] == 0) matched++;
    
    for (int r = 0; r < n; r++) {
        // Add s[r] to window
        int idx = s[r] - 'a';
        have[idx]++;
        if (have[idx] == need[idx]) matched++;
        else if (have[idx] == need[idx] + 1) matched--;  // Was matched, now over
        
        // Remove leftmost if window exceeds size m
        if (r >= m) {
            idx = s[r - m] - 'a';
            have[idx]--;
            if (have[idx] == need[idx]) matched++;
            else if (have[idx] == need[idx] - 1) matched--;  // Was matched, now under
        }
        
        if (matched == 26) return true;  // All 26 chars have matching freq
    }
    return false;
}
```

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Using sliding window with negative numbers for sum constraint | Use prefix sum + hashmap instead |
| Forgetting to shrink (just expand) | Always have shrink condition |
| Recording answer at wrong time | Longest: record after shrink. Shortest: record before shrink |
| Off-by-one on fixed window | Window is full when `r >= k - 1`, not `r >= k` |
| Not handling empty result | Initialize `best` appropriately (INT_MAX for min, 0 for max) |

---

## Time & Space Complexity

| Technique | Time | Space | Key Insight |
|-----------|------|-------|-------------|
| Fixed window | O(n) | O(1) or O(k) | Add right, remove left |
| Variable window | O(n) | O(distinct) | Each element enters/leaves once |
| atMost trick | O(n) | O(distinct) | Two calls to atMost |
| Freq match | O(n) | O(26) = O(1) | Track matched chars |

---

## Related Patterns
- [Two Pointers](01_Two_Pointers.md) — sliding window IS a specialized two-pointer
- [Prefix Sum](04_Prefix_Sum_Difference_Array.md) — alternative when negative numbers break window
- [Monotonic Queue](12_Monotonic_Queue_Deque.md) — for "max/min in sliding window"
- [Hashing](05_Hashing.md) — frequency tracking within windows
