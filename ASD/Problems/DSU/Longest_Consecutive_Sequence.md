# Longest Consecutive Sequence — LC #128

**Pattern:** Union Find / HashSet  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta  
**Link:** [LeetCode #128](https://leetcode.com/problems/longest-consecutive-sequence/)

---

## Problem Statement

Given unsorted array, find length of longest consecutive elements sequence in O(N) time.

### Examples

```
Input: [100, 4, 200, 1, 3, 2]
Output: 4  (sequence: [1,2,3,4])
```

---

## 🔑 Hook
> "HashSet approach: only start counting from sequence start (num-1 not in set). DSU approach: union consecutive numbers, track component sizes."

---

## Approach 1 — Sort — O(N log N)

```cpp
int longestConsecutive(vector<int>& nums) {
    if (nums.empty()) return 0;
    sort(nums.begin(), nums.end());
    nums.erase(unique(nums.begin(), nums.end()), nums.end());
    
    int maxLen = 1, curr = 1;
    for (int i = 1; i < nums.size(); i++) {
        if (nums[i] == nums[i-1] + 1) curr++;
        else curr = 1;
        maxLen = max(maxLen, curr);
    }
    return maxLen;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(1) |

---

## Approach 2 — HashSet (Optimal) — O(N) ⭐

```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_set<int> numSet(nums.begin(), nums.end());
    int maxLen = 0;
    
    for (int num : numSet) {
        // Only start counting from sequence beginning
        if (!numSet.count(num - 1)) {
            int curr = num, len = 1;
            while (numSet.count(curr + 1)) {
                curr++;
                len++;
            }
            maxLen = max(maxLen, len);
        }
    }
    return maxLen;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 3 — Union Find — O(N)

```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_map<int, int> parent;  // num → parent
    unordered_map<int, int> size;    // root → size
    
    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };
    
    for (int num : nums) {
        if (parent.count(num)) continue;  // Duplicate
        parent[num] = num;
        size[num] = 1;
        
        // Union with neighbors if they exist
        if (parent.count(num - 1)) {
            int px = find(num), py = find(num - 1);
            if (px != py) {
                parent[px] = py;
                size[py] += size[px];
            }
        }
        if (parent.count(num + 1)) {
            int px = find(num), py = find(num + 1);
            if (px != py) {
                parent[px] = py;
                size[py] += size[px];
            }
        }
    }
    
    int maxLen = 0;
    for (auto& [root, sz] : size)
        maxLen = max(maxLen, sz);
    return maxLen;
}
```

| Time | Space |
|------|-------|
| O(N × α(N)) ≈ O(N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Sort | O(N log N) | O(1) | Not optimal |
| HashSet | O(N) | O(N) | Cleanest optimal |
| DSU | O(N) | O(N) | Over-engineered but teaches DSU |

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)
- [Hashing](../../Patterns/05_Hashing.md)
