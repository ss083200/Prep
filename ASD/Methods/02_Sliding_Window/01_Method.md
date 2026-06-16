# Sliding Window — The Method

> **When to use:** Find optimal subarray/substring of variable or fixed size satisfying a condition. "Contiguous elements" + "min/max/count" = sliding window.

---

## The Mental Model

```mermaid
flowchart LR
    A["Brute force:<br/>Try ALL subarrays O(n²)"] --> B["Sliding window:<br/>EXPAND right, SHRINK left<br/>O(n)"]
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  THE WINDOW INVARIANT:                                                ║
║                                                                        ║
║  Maintain a window [left, right] such that:                           ║
║    1. EXPAND: Move right to include more elements                    ║
║    2. CHECK: Does window violate the constraint?                     ║
║    3. SHRINK: Move left until constraint is satisfied again          ║
║    4. RECORD: Update answer with current valid window                ║
║                                                                        ║
║  Key insight: left only moves forward, right only moves forward.     ║
║  Total pointer movements: O(n) + O(n) = O(n) overall.               ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## The Two Templates

### Template 1: Variable-Size Window (Shrink when invalid)

Used for: "Find **longest/shortest** subarray where [condition]"

```cpp
int left = 0;
int answer = 0;  // or INT_MAX for shortest

for (int right = 0; right < n; right++) {
    // EXPAND: add nums[right] to window state
    windowState.add(nums[right]);
    
    // SHRINK: while window is invalid, remove from left
    while (windowIsInvalid()) {
        windowState.remove(nums[left]);
        left++;
    }
    
    // RECORD: window [left, right] is now valid
    answer = max(answer, right - left + 1);  // longest
    // answer = min(answer, right - left + 1);  // shortest (move inside while)
}
```

### Template 2: Fixed-Size Window (size = k)

Used for: "Find max/min of all subarrays of size k"

```cpp
int windowSum = 0;

for (int right = 0; right < n; right++) {
    windowSum += nums[right];  // expand
    
    if (right >= k - 1) {       // window reached size k
        answer = max(answer, windowSum);
        windowSum -= nums[right - k + 1];  // shrink (slide forward)
    }
}
```

---

## The Decision Tree

```mermaid
flowchart TD
    A["Problem mentions 'subarray' or 'substring'?"] --> B{"Fixed size k<br/>OR variable size?"}
    B -->|"Fixed (window of size k)"| C["Template 2:<br/>Add right, remove leftmost<br/>when window exceeds k"]
    B -->|"Variable"| D{"Find longest<br/>OR shortest?"}
    D -->|"LONGEST valid"| E["Template 1:<br/>Shrink while INVALID<br/>Record after shrinking"]
    D -->|"SHORTEST valid"| F["Template 1 variant:<br/>Shrink while VALID<br/>Record BEFORE shrinking"]
    D -->|"Count of valid"| G["Template 1 + math:<br/>All subarrays ending at right<br/>with left..right valid = right-left+1"]
```

---

## Example 1: Minimum Window Substring (LC 76) — Shortest Valid

**Problem:** Find smallest substring of `s` containing all chars of `t`.

**Identification:** "Smallest substring" + "containing all" = Shrinkable window, find shortest.

```cpp
string minWindow(string s, string t) {
    unordered_map<char, int> need;  // chars we need and their counts
    for (char c : t) need[c]++;
    
    int required = need.size();   // number of unique chars to satisfy
    int formed = 0;               // how many unique chars are currently satisfied
    
    unordered_map<char, int> windowCounts;
    int left = 0;
    int minLen = INT_MAX, minStart = 0;
    
    for (int right = 0; right < s.size(); right++) {
        // EXPAND: add s[right] to window
        char c = s[right];
        windowCounts[c]++;
        if (need.count(c) && windowCounts[c] == need[c]) {
            formed++;  // one more unique char is satisfied
        }
        
        // SHRINK: while window is VALID (has all chars), try to minimize
        while (formed == required) {
            // RECORD: this valid window might be the answer
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                minStart = left;
            }
            
            // Remove from left
            char leftChar = s[left];
            windowCounts[leftChar]--;
            if (need.count(leftChar) && windowCounts[leftChar] < need[leftChar]) {
                formed--;  // lost a required char
            }
            left++;
        }
    }
    
    return minLen == INT_MAX ? "" : s.substr(minStart, minLen);
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  s = "ADOBECODEBANC", t = "ABC"                                      ║
║                                                                        ║
║  Step 1: right reaches 'C' at index 5 → window "ADOBEC" has A,B,C   ║
║    → VALID! Shrink from left.                                        ║
║    Remove A → "DOBEC" still has... no A! → INVALID. Stop.           ║
║    Best so far: "ADOBEC" (len 6)                                     ║
║                                                                        ║
║  Step 2: right reaches 'B' at index 9 → window "DOBECODEB" wait...  ║
║    Actually window is "BECODEB" ... let me trace properly.           ║
║    Eventually finds "BANC" (len 4) as the shortest. ✓                ║
║                                                                        ║
║  Pattern: "Find SHORTEST" → shrink while VALID, record inside shrink║
╚════════════════════════════════════════════════════════════════════════╝
```

**Link:** [Problem](../Problems/Sliding_Window/Minimum_Window_Substring.md) | [Pattern](../Patterns/02_Sliding_Window.md)

---

## Example 2: Longest Substring Without Repeating Characters (LC 3) — Longest Valid

**Problem:** Find length of longest substring without repeating characters.

**Identification:** "Longest substring" + "no repeats" = Expand, shrink when duplicate found.

```cpp
int lengthOfLongestSubstring(string s) {
    unordered_set<char> windowChars;
    int left = 0, maxLen = 0;
    
    for (int right = 0; right < s.size(); right++) {
        // SHRINK: while window has duplicate of s[right]
        while (windowChars.count(s[right])) {
            windowChars.erase(s[left]);
            left++;
        }
        
        // EXPAND: add s[right]
        windowChars.insert(s[right]);
        
        // RECORD: current window is valid (no repeats)
        maxLen = max(maxLen, right - left + 1);
    }
    
    return maxLen;
}
```

**Link:** [Problem](../Problems/Arrays_Strings/Longest_Substring_No_Repeat.md)

---

## Example 3: Longest Repeating Character Replacement (LC 424) — Longest with Condition

**Problem:** Longest substring where you can replace at most `k` characters to make all same.

**Key insight:** Window is valid if `windowSize - maxFreqChar <= k` (replacements needed ≤ k).

```cpp
int characterReplacement(string s, int k) {
    vector<int> freq(26, 0);
    int left = 0, maxFreq = 0, maxLen = 0;
    
    for (int right = 0; right < s.size(); right++) {
        // EXPAND: add s[right]
        freq[s[right] - 'A']++;
        maxFreq = max(maxFreq, freq[s[right] - 'A']);
        
        // SHRINK: if replacements needed > k
        int windowSize = right - left + 1;
        if (windowSize - maxFreq > k) {
            freq[s[left] - 'A']--;
            left++;
        }
        
        // RECORD
        maxLen = max(maxLen, right - left + 1);
    }
    
    return maxLen;
}
```

**Link:** [Problem](../Problems/Sliding_Window/Longest_Repeating_Char_Replacement.md)

---

## Example 4: Subarrays with K Different Integers (LC 992) — Exact Count Trick

**Problem:** Count subarrays with **exactly** k distinct integers.

**Key insight:** `exactly(k) = atMost(k) - atMost(k-1)`

```cpp
int subarraysWithKDistinct(vector<int>& nums, int k) {
    return atMostK(nums, k) - atMostK(nums, k - 1);
}

int atMostK(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    int left = 0, count = 0;
    
    for (int right = 0; right < nums.size(); right++) {
        // EXPAND
        if (freq[nums[right]]++ == 0) k--;  // new distinct element
        
        // SHRINK: too many distinct
        while (k < 0) {
            if (--freq[nums[left]] == 0) k++;
            left++;
        }
        
        // RECORD: all subarrays ending at right with ≤ k distinct
        count += right - left + 1;
    }
    
    return count;
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  THE "EXACTLY K" TRICK:                                               ║
║                                                                        ║
║  Many problems ask for EXACTLY K. Direct sliding window is hard.     ║
║  Instead: exactly(k) = atMost(k) - atMost(k-1)                      ║
║                                                                        ║
║  Works because atMost(k) counts windows with 1,2,...,k distinct.     ║
║  Subtracting atMost(k-1) leaves only those with exactly k.           ║
║                                                                        ║
║  Same trick works for:                                                ║
║  • Count Subarrays with K Odd Numbers → atMost(k) - atMost(k-1)     ║
║  • Binary Subarrays With Sum → atMost(goal) - atMost(goal-1)        ║
╚════════════════════════════════════════════════════════════════════════╝
```

**Link:** [Problem](../Problems/Sliding_Window/Subarrays_With_K_Distinct.md)

---

## Example 5: Minimum Size Subarray Sum (LC 209) — Shortest Valid

**Problem:** Shortest subarray with sum ≥ target.

```cpp
int minSubArrayLen(int target, vector<int>& nums) {
    int left = 0, windowSum = 0, minLen = INT_MAX;
    
    for (int right = 0; right < nums.size(); right++) {
        windowSum += nums[right];
        
        // SHRINK: while window sum is still valid (≥ target), minimize
        while (windowSum >= target) {
            minLen = min(minLen, right - left + 1);  // record INSIDE shrink
            windowSum -= nums[left];
            left++;
        }
    }
    
    return minLen == INT_MAX ? 0 : minLen;
}
```

**Link:** [Problem](../Problems/Sliding_Window/Minimum_Size_Subarray_Sum.md)

---

## When Sliding Window DOESN'T Work

| Scenario | Why | Use Instead |
|----------|-----|-------------|
| Elements can be negative | Expanding might decrease sum, shrinking might increase | Prefix sum + hash |
| Non-contiguous elements needed | Window must be contiguous | DP or Two Pointers |
| Need ALL subarrays of all sizes | Not just one optimal | Prefix sum |
| Constraint involves elements far apart | Window can't "reach" them | Binary search + prefix |

---

## Problem List for Sliding Window

| Problem | Type | Key Idea | Link |
|---------|------|----------|------|
| Max Sum Subarray Size K | Fixed | Sum window, slide | [Problem](../Problems/Sliding_Window/Max_Sum_Subarray_K.md) |
| Minimum Window Substring | Shortest valid | Shrink while valid | [Problem](../Problems/Sliding_Window/Minimum_Window_Substring.md) |
| Longest Substring No Repeat | Longest valid | Shrink while invalid | [Problem](../Problems/Arrays_Strings/Longest_Substring_No_Repeat.md) |
| Longest Repeating Char Replacement | Longest valid | maxFreq trick | [Problem](../Problems/Sliding_Window/Longest_Repeating_Char_Replacement.md) |
| Permutation in String | Fixed (same size as pattern) | Freq match | [Problem](../Problems/Sliding_Window/Permutation_in_String.md) |
| Fruit Into Baskets | Longest with ≤2 distinct | Track distinct count | [Problem](../Problems/Sliding_Window/Fruit_Into_Baskets.md) |
| Minimum Size Subarray Sum | Shortest valid | Shrink while valid | [Problem](../Problems/Sliding_Window/Minimum_Size_Subarray_Sum.md) |
| Subarrays with K Distinct | Exact count | atMost(k) - atMost(k-1) | [Problem](../Problems/Sliding_Window/Subarrays_With_K_Distinct.md) |
| Substring Concatenation All Words | Fixed (word_len × count) | HashMap sliding | [Problem](../Problems/Sliding_Window/Substring_Concatenation_Words.md) |
| Sliding Window Maximum | Fixed | Monotonic deque | [Pattern](../Patterns/12_Monotonic_Queue_Deque.md) |
