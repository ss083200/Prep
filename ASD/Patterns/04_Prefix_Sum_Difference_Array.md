# 04 — Prefix Sum & Difference Array

> **Recognize me when:** you need **range sums** answered many times, or you apply **many range updates** then read the array once. Prefix sums turn O(n) range queries into O(1); difference arrays turn O(n) range updates into O(1).

---

## Part A — Prefix Sum (fast range queries)

Precompute `pre[i] = a[0] + ... + a[i-1]`. Then `sum(l..r) = pre[r+1] - pre[l]` in O(1).

```mermaid
flowchart LR
    A["a = [2,4,1,3]"] --> P["pre = [0,2,6,7,10]"]
    P --> Q["sum(1..2) = pre[3]-pre[1] = 7-2 = 5"]
```

```cpp
vector<long long> buildPrefix(vector<int>& a) {
    int n = a.size();
    vector<long long> pre(n + 1, 0);
    for (int i = 0; i < n; i++) pre[i + 1] = pre[i] + a[i];
    return pre;
}
long long rangeSum(vector<long long>& pre, int l, int r) {
    return pre[r + 1] - pre[l];          // inclusive [l, r]
}
```

### The killer combo: prefix sum + hashmap

"Count subarrays with sum = k" (works with negatives, where sliding window fails). Store how many times each prefix sum has occurred; a subarray sums to `k` iff `pre[r] - pre[l] = k`.

```cpp
int subarraySumEqualsK(vector<int>& nums, int k) {
    unordered_map<long long, int> prefixCount{{0, 1}};  // empty prefix has sum 0
    long long runningSum = 0;
    int count = 0;

    for (int num : nums) {
        runningSum += num;

        // How many earlier prefixes give us a subarray summing to k?
        // If runningSum - earlierSum == k, then earlierSum == runningSum - k
        count += prefixCount[runningSum - k];

        prefixCount[runningSum]++;
    }

    return count;
}
```

> **Why hashmap:** for each right endpoint, we need the number of left endpoints with `pre[l] = pre[r] - k`. The map gives that count in O(1) → total O(n).

---

## Part B — 2D Prefix Sum

`pre[i][j]` = sum of the sub-rectangle from (0,0) to (i-1,j-1). Sub-rectangle sum via inclusion–exclusion.

```cpp
// build
vector<vector<long long>> pre(R+1, vector<long long>(C+1, 0));
for (int i = 0; i < R; i++)
  for (int j = 0; j < C; j++)
    pre[i+1][j+1] = mat[i][j] + pre[i][j+1] + pre[i+1][j] - pre[i][j];

// query rectangle (r1,c1)..(r2,c2) inclusive
long long sumRegion(int r1,int c1,int r2,int c2){
    return pre[r2+1][c2+1] - pre[r1][c2+1] - pre[r2+1][c1] + pre[r1][c1];
}
```

```mermaid
flowchart TD
    note["Region = Big − Top − Left + TopLeft<br/>(inclusion–exclusion: TopLeft subtracted twice, add back once)"]
```

---

## Part C — Difference Array (fast range updates)

To add `val` to every element in `[l, r]` cheaply, record only the **boundaries**: `diff[l] += val`, `diff[r+1] -= val`. After all updates, a prefix sum of `diff` reconstructs the final array.

```mermaid
flowchart LR
    U["add +5 to [1,3]"] --> D["diff[1]+=5, diff[4]-=5"]
    D --> R["prefix-sum diff → final array"]
```

```cpp
// Apply ranges [l,r] += val, then materialize.
vector<long long> applyRangeUpdates(int n, vector<array<int,3>>& ops) {
    vector<long long> diff(n + 1, 0);

    for (auto& [left, right, val] : ops) {
        diff[left] += val;       // start adding from 'left'
        diff[right + 1] -= val;  // stop adding after 'right'
    }

    // Prefix sum of the diff array gives the final values
    vector<long long> result(n);
    long long runningSum = 0;
    for (int i = 0; i < n; i++) {
        runningSum += diff[i];
        result[i] = runningSum;
    }

    return result;
}
```

Classic use: LC #1109 Corporate Flight Bookings, LC #370 Range Addition.

> **Mental model:** prefix sum and difference array are **inverses**. Prefix sum integrates; difference array differentiates. Range-update-then-query-once = difference array; query-range-many-times = prefix sum.

---

## Recognition Signals

- "Sum of subarray/submatrix" queried repeatedly → prefix sum.
- "Count subarrays/submatrices with sum = k / divisible by k" → prefix sum + hashmap.
- "Apply many range increments, then read final array" → difference array.
- "Number of intervals covering each point" / car pooling → difference array.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Running Sum of 1d Array (LC #1480) | Easy | Basic prefix |
| Range Sum Query – Immutable (LC #303) | Easy | Prefix |
| Subarray Sum Equals K (LC #560) | Medium | Prefix + hashmap |
| Range Sum Query 2D – Immutable (LC #304) | Medium | 2D prefix |
| Contiguous Array (LC #525) | Medium | Prefix + hashmap |
| Corporate Flight Bookings (LC #1109) | Medium | Difference array |
| Car Pooling (LC #1094) | Medium | Difference array |
| Subarray Sums Divisible by K (LC #974) | Medium | Prefix mod + hashmap |
| Maximum Sum of 3 Non-Overlapping Subarrays (LC #689) | Hard | Prefix + DP |

---

## Related Files
- Patterns: [Sliding Window](02_Sliding_Window.md), [Kadane's Subarray](07_Kadanes_Subarray.md)
- Concepts: [Arrays & Strings](../Concepts/Arrays_and_Strings.md), [Hash Tables](../Concepts/Hash_Tables.md), [Fenwick Tree](../Concepts/Fenwick_Tree_BIT.md)
- Problems: [Arrays & Strings](../Problems/Arrays_Strings/README.md)
