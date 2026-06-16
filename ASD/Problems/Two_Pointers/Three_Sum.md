# Three Sum — LC #15

**Pattern:** Sort + Two Pointers  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #15](https://leetcode.com/problems/3sum/)

---

## Problem Statement

Given an integer array `nums`, return all the triplets `[nums[i], nums[j], nums[k]]` such that `i != j`, `i != k`, and `j != k`, and `nums[i] + nums[j] + nums[k] == 0`.

Notice that the solution set must not contain duplicate triplets.

### Examples

**Example 1:**
```
Input: nums = [-1, 0, 1, 2, -1, -4]
Output: [[-1, -1, 2], [-1, 0, 1]]
Explanation: 
nums[0] + nums[1] + nums[2] = (-1) + 0 + 1 = 0
nums[1] + nums[2] + nums[4] = 0 + 1 + (-1) = 0
nums[0] + nums[3] + nums[4] = (-1) + 2 + (-1) = 0
The distinct triplets are [-1,0,1] and [-1,-1,2].
Notice the order of output and triplets doesn't matter.
```

**Example 2:**
```
Input: nums = [0, 1, 1]
Output: []
Explanation: The only possible triplet does not sum up to 0.
```

**Example 3:**
```
Input: nums = [0, 0, 0]
Output: [[0, 0, 0]]
```

### Constraints
- `3 <= nums.length <= 3000`
- `-10⁵ <= nums[i] <= 10⁵`

---

## Intuition

This is an extension of Two Sum. The key insight is:
1. **Sort** the array first — this enables both duplicate skipping and two-pointer technique.
2. **Fix one element** (`nums[i]`) and reduce to a **Two Sum** problem on the remaining subarray `[i+1, n-1]`.
3. Since the subarray is sorted, use **opposite-direction two pointers** to find pairs summing to `-nums[i]`.
4. **Skip duplicates** at every level (outer loop and inner pointers) to avoid repeated triplets.

---

## Brute Force — O(N³)

**Approach:** Try all possible triplets. Use a set to avoid duplicates.

```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    set<vector<int>> res;
    sort(nums.begin(), nums.end());
    int n = nums.size();
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)
            for (int k = j + 1; k < n; k++)
                if (nums[i] + nums[j] + nums[k] == 0)
                    res.insert({nums[i], nums[j], nums[k]});
    return vector<vector<int>>(res.begin(), res.end());
}
```

**Problem:** O(N³) is too slow for N=3000 (27 billion ops). We need to eliminate one loop.

---

## Optimal — O(N²) time, O(1) extra space

**Approach:** 
1. Sort the array.
2. For each index `i`, set `target = -nums[i]`. Use two pointers `l = i+1` and `r = n-1`.
3. If `nums[l] + nums[r] < target` → move `l` right (need larger sum).
4. If `nums[l] + nums[r] > target` → move `r` left (need smaller sum).
5. If equal → found a triplet. Skip duplicate values of `l` and `r`.
6. Skip duplicate values of `i` in the outer loop.

```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> res;
    int n = nums.size();
    for (int i = 0; i < n - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;   // skip dup i
        int l = i + 1, r = n - 1, target = -nums[i];
        while (l < r) {
            int sum = nums[l] + nums[r];
            if (sum < target)      l++;
            else if (sum > target) r--;
            else {
                res.push_back({nums[i], nums[l], nums[r]});
                while (l < r && nums[l] == nums[l + 1]) l++;   // skip dup l
                while (l < r && nums[r] == nums[r - 1]) r--;   // skip dup r
                l++; r--;
            }
        }
    }
    return res;
}
```

### Dry Run
```
nums = [-1, 0, 1, 2, -1, -4]
After sort: [-4, -1, -1, 0, 1, 2]

i=0, nums[i]=-4, target=4
  l=1(-1), r=5(2): sum=1 < 4 → l++
  l=2(-1), r=5(2): sum=1 < 4 → l++
  l=3(0), r=5(2): sum=2 < 4 → l++
  l=4(1), r=5(2): sum=3 < 4 → l++
  l=5 >= r → done

i=1, nums[i]=-1, target=1
  l=2(-1), r=5(2): sum=1 == 1 → triplet [-1,-1,2] ✓
  skip dup l (nums[2]==nums[3]? no), skip dup r → l=3, r=4
  l=3(0), r=4(1): sum=1 == 1 → triplet [-1,0,1] ✓
  l=4 >= r → done

i=2, nums[i]=-1 == nums[1] → skip (duplicate)

i=3, nums[i]=0, target=0
  l=4(1), r=5(2): sum=3 > 0 → r--
  l=4 >= r → done

Result: [[-1,-1,2], [-1,0,1]]
```

### Why duplicate skipping works
- Outer loop: If `nums[i] == nums[i-1]`, any triplet starting with this value was already found.
- Inner loop: After finding a match, skip identical values at `l` and `r` to avoid adding the same triplet again.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Brute Force | O(N³) | O(N) for set |
| Optimal | O(N²) | O(1) extra (O(N) for sort in some impls) |

---

## Similar Problems
- Two Sum (LC #1)
- 3Sum Closest (LC #16)
- 4Sum (LC #18)
- 3Sum Smaller (LC #259)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
