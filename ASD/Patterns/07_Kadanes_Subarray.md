# 07 — Kadane's Algorithm (Maximum Subarray)

> **Recognize me when:** you need the **maximum (or minimum) sum/product of a contiguous subarray**. Brute force checks all O(n²) subarrays; Kadane's does it in **O(n)** with a single running decision: extend the current subarray or start fresh.

---

## The Idea

At each index, the best subarray ending here is either:
- **just this element**, or
- **this element + the best subarray ending at the previous index** (if that was positive).

```mermaid
flowchart LR
    note["cur = max(a[i], cur + a[i])<br/>If cur ran negative, drop it and restart at a[i]."]
```

```mermaid
flowchart TD
    Start["cur = a[0], best = a[0]"] --> Step["for i in 1..n-1"]
    Step --> Dec{"cur + a[i] vs a[i]"}
    Dec -->|"cur+a[i] bigger"| Ext["cur = cur + a[i] (extend)"]
    Dec -->|"a[i] bigger"| Res["cur = a[i] (restart)"]
    Ext --> Upd["best = max(best, cur)"]
    Res --> Upd
    Upd --> Step
```

---

## Template — Maximum Subarray Sum (LC #53)

```cpp
int maxSubArray(vector<int>& a) {
    int cur = a[0], best = a[0];
    for (int i = 1; i < (int)a.size(); i++) {
        cur = max(a[i], cur + a[i]);     // extend or restart
        best = max(best, cur);           // track global best
    }
    return best;
}
```

> **Key intuition:** a negative running sum can only hurt future subarrays, so the moment `cur` would be better off discarded (`cur + a[i] < a[i]`), we restart. `best` separately remembers the maximum ever seen.

To also recover the **subarray bounds**, track the start index when you restart and update `bestL/bestR` when `cur` beats `best`.

---

## Variant — Maximum Product Subarray (LC #152)

Products flip sign with negatives, so track **both** the running max and running min (a large negative × negative can become the new max).

```cpp
int maxProduct(vector<int>& a) {
    int best = a[0], curMax = a[0], curMin = a[0];
    for (int i = 1; i < (int)a.size(); i++) {
        if (a[i] < 0) swap(curMax, curMin);   // negative flips roles
        curMax = max(a[i], curMax * a[i]);
        curMin = min(a[i], curMin * a[i]);
        best = max(best, curMax);
    }
    return best;
}
```

---

## Variant — Maximum Circular Subarray (LC #918)

Answer is either a normal Kadane max, **or** total − (minimum subarray) for the wrap-around case.

```cpp
int maxCircular(vector<int>& nums) {
    int totalSum = 0;
    int currentMax = 0, maxSubarraySum = INT_MIN;
    int currentMin = 0, minSubarraySum = INT_MAX;

    for (int num : nums) {
        // Standard Kadane for max subarray
        currentMax = max(num, currentMax + num);
        maxSubarraySum = max(maxSubarraySum, currentMax);

        // Kadane for min subarray (to find the "hole" in the wrap case)
        currentMin = min(num, currentMin + num);
        minSubarraySum = min(minSubarraySum, currentMin);

        totalSum += num;
    }
    if (maxSum < 0) return maxSum;         // all negative → no wrap
    return max(maxSum, total - minSum);   // wrap = total minus min subarray
}
```

```mermaid
flowchart LR
    note["Non-wrap: standard Kadane.<br/>Wrap: total − minSubarray.<br/>Guard: if all negatives, return maxSum (don't pick empty)."]
```

---

## Recognition Signals

- "Maximum/minimum sum of a **contiguous** subarray."
- "Maximum product subarray" → track max & min.
- "Circular array" max subarray → total − min subarray.
- Need O(n), single pass, constant space.
- It's the 1D DP base case (`dp[i]` = best ending at i) — see [DP Concepts](../Concepts/Dynamic_Programming_Concepts.md).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Maximum Subarray (LC #53) | Medium | Classic Kadane |
| Best Time to Buy/Sell Stock (LC #121) | Easy | Kadane on diffs |
| Maximum Product Subarray (LC #152) | Medium | Track max & min |
| Maximum Sum Circular Subarray (LC #918) | Medium | Wrap-around |
| Maximum Absolute Sum of Any Subarray (LC #1749) | Medium | max & min Kadane |

---

## Related Files
- Patterns: [Prefix Sum](04_Prefix_Sum_Difference_Array.md), [Sliding Window](02_Sliding_Window.md), [DP Fibonacci/Linear](44_DP_Fibonacci_Linear.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md), [Arrays & Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Arrays & Strings](../Problems/Arrays_Strings/README.md)
