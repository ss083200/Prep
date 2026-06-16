# Four Sum — LC #18

**Pattern:** Sort + Two Pointers  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #18](https://leetcode.com/problems/4sum/)

---

## Problem Statement

Given an array `nums` of `n` integers, return an array of all the **unique** quadruplets `[nums[a], nums[b], nums[c], nums[d]]` such that:
- `0 <= a, b, c, d < n`
- `a`, `b`, `c`, and `d` are **distinct**.
- `nums[a] + nums[b] + nums[c] + nums[d] == target`

You may return the answer in **any order**.

### Examples

**Example 1:**
```
Input: nums = [1, 0, -1, 0, -2, 2], target = 0
Output: [[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]
```

**Example 2:**
```
Input: nums = [2, 2, 2, 2, 2], target = 8
Output: [[2, 2, 2, 2]]
```

### Constraints
- `1 <= nums.length <= 200`
- `-10⁹ <= nums[i] <= 10⁹`
- `-10⁹ <= target <= 10⁹`

---

## Intuition

Extension of 3Sum: fix two elements with nested loops, then use two pointers for the remaining pair. Same duplicate-skipping logic at each level.

**Key detail:** Use `long long` for intermediate sums to avoid integer overflow since values can be up to 10⁹.

---

## Optimal — O(N³) time

```cpp
vector<vector<int>> fourSum(vector<int>& nums, int target) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> res;
    int n = nums.size();
    for (int i = 0; i < n - 3; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        for (int j = i + 1; j < n - 2; j++) {
            if (j > i + 1 && nums[j] == nums[j - 1]) continue;
            int l = j + 1, r = n - 1;
            long long t = (long long)target - nums[i] - nums[j];
            while (l < r) {
                long long sum = (long long)nums[l] + nums[r];
                if (sum < t)      l++;
                else if (sum > t) r--;
                else {
                    res.push_back({nums[i], nums[j], nums[l], nums[r]});
                    while (l < r && nums[l] == nums[l + 1]) l++;
                    while (l < r && nums[r] == nums[r - 1]) r--;
                    l++; r--;
                }
            }
        }
    }
    return res;
}
```

### Dry Run
```
nums = [1, 0, -1, 0, -2, 2], target = 0
After sort: [-2, -1, 0, 0, 1, 2]

i=0 (nums[i]=-2):
  j=1 (nums[j]=-1), t=0-(-2)-(-1)=3
    l=2(0), r=5(2): sum=2 < 3 → l++
    l=3(0), r=5(2): sum=2 < 3 → l++
    l=4(1), r=5(2): sum=3 == 3 → [-2,-1,1,2] ✓
  j=2 (nums[j]=0), t=0-(-2)-0=2
    l=3(0), r=5(2): sum=2 == 2 → [-2,0,0,2] ✓
    l=4(1), r=4: done
  j=3: nums[3]=0==nums[2], skip

i=1 (nums[i]=-1):
  j=2 (nums[j]=0), t=0-(-1)-0=1
    l=3(0), r=5(2): sum=2 > 1 → r--
    l=3(0), r=4(1): sum=1 == 1 → [-1,0,0,1] ✓

Result: [[-2,-1,1,2], [-2,0,0,2], [-1,0,0,1]] ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N³) | O(1) extra |

---

## Similar Problems
- 3Sum (LC #15)
- Two Sum (LC #1)
- 4Sum II (LC #454) — different approach (hashing)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
