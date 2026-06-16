# Binary Search — The Method

> **When to use:** Search space has monotonic property (sorted array, or answer has "all true then all false" pattern). Reduce O(n) → O(log n).

---

## The Core Insight

```
╔════════════════════════════════════════════════════════════════════════╗
║  Binary search works whenever you can define a PREDICATE:            ║
║                                                                        ║
║    predicate(x) → boolean                                            ║
║                                                                        ║
║  Such that the search space looks like:                               ║
║                                                                        ║
║    F F F F F F T T T T T T T T T                                     ║
║                ↑                                                       ║
║         Find this boundary!                                           ║
║                                                                        ║
║  Binary search finds the FIRST TRUE (or LAST FALSE) in O(log n).    ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## The Three Templates

### Template 1: Standard (Find Exact Value)

```cpp
int binarySearch(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;
    
    while (left <= right) {  // Note: <=
        int mid = left + (right - left) / 2;  // avoid overflow
        
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    
    return -1;  // not found
}
```

### Template 2: Find First True (Lower Bound)

```cpp
// Find first index where predicate is true
// Search space: [lo, hi] inclusive
int findFirst(int lo, int hi) {
    while (lo < hi) {  // Note: <  (NOT <=)
        int mid = lo + (hi - lo) / 2;
        
        if (predicate(mid)) {
            hi = mid;       // mid might be answer, search left
        } else {
            lo = mid + 1;   // mid is NOT answer, skip it
        }
    }
    
    return lo;  // lo == hi == first true
}
```

### Template 3: Find Last True (Upper Bound)

```cpp
// Find last index where predicate is true
int findLast(int lo, int hi) {
    while (lo < hi) {
        int mid = lo + (hi - lo + 1) / 2;  // Note: +1 to avoid infinite loop
        
        if (predicate(mid)) {
            lo = mid;       // mid might be answer, search right
        } else {
            hi = mid - 1;   // mid is NOT answer, skip it
        }
    }
    
    return lo;  // lo == hi == last true
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  WHY +1 in "Find Last True"?                                         ║
║                                                                        ║
║  When lo + 1 == hi:                                                   ║
║    mid = lo + (hi - lo) / 2 = lo + 0 = lo                           ║
║    If predicate(lo) is true → lo = mid = lo → INFINITE LOOP!        ║
║                                                                        ║
║  With +1:                                                             ║
║    mid = lo + (hi - lo + 1) / 2 = lo + 1 = hi                       ║
║    If predicate(hi) is true → lo = hi → loop ends ✓                 ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Decision Framework

```mermaid
flowchart TD
    A["Problem has monotonic property?"] --> B{"What are you searching?"}
    B -->|"Exact value in sorted array"| C["Template 1<br/>while left <= right"]
    B -->|"First element ≥ target"| D["Template 2: lower_bound<br/>predicate: arr[mid] >= target"]
    B -->|"Last element ≤ target"| E["Template 3: upper_bound<br/>predicate: arr[mid] <= target"]
    B -->|"Minimum answer satisfying constraint"| F["Binary Search on Answer<br/>Template 2 on answer space"]
    B -->|"Maximum answer satisfying constraint"| G["Binary Search on Answer<br/>Template 3 on answer space"]
```

---

## Example 1: Search in Rotated Sorted Array (LC 33)

**Problem:** Find target in rotated sorted array.

**Key insight:** One half is always sorted. Determine which half target belongs to.

```cpp
int search(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (nums[mid] == target) return mid;
        
        // Determine which half is sorted
        if (nums[left] <= nums[mid]) {
            // LEFT half is sorted
            if (nums[left] <= target && target < nums[mid]) {
                right = mid - 1;  // target in sorted left half
            } else {
                left = mid + 1;   // target in right half
            }
        } else {
            // RIGHT half is sorted
            if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;   // target in sorted right half
            } else {
                right = mid - 1;  // target in left half
            }
        }
    }
    
    return -1;
}
```

**Link:** [Problem](../Problems/Binary_Search/Search_Rotated_Array.md)

---

## Example 2: Koko Eating Bananas (LC 875) — Binary Search on Answer

**Problem:** Minimum eating speed to finish all piles in h hours.

**Identification:** "Find minimum X such that some condition is satisfied" → Binary search on X.

```cpp
int minEatingSpeed(vector<int>& piles, int h) {
    // Answer space: [1, max(piles)]
    int lo = 1, hi = *max_element(piles.begin(), piles.end());
    
    // Predicate: can finish at speed mid within h hours?
    auto canFinish = [&](int speed) -> bool {
        long hours = 0;
        for (int pile : piles) {
            hours += (pile + speed - 1) / speed;  // ceil division
        }
        return hours <= h;
    };
    
    // Find FIRST speed where canFinish is true (Template 2)
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canFinish(mid)) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    
    return lo;
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  BINARY SEARCH ON ANSWER — The Pattern:                               ║
║                                                                        ║
║  1. Identify what you're searching for (the "answer")                ║
║  2. Determine the range [lo, hi] of possible answers                 ║
║  3. Write a predicate: "Is this answer feasible?"                    ║
║  4. The predicate is monotonic:                                       ║
║     • Too small → infeasible (false)                                 ║
║     • Large enough → feasible (true)                                 ║
║  5. Binary search for the boundary                                    ║
║                                                                        ║
║  Classic problems using this:                                         ║
║  • Koko Eating Bananas: min speed                                    ║
║  • Ship Packages in D Days: min capacity                             ║
║  • Split Array Largest Sum: min largest sum                          ║
║  • Magnetic Force: max min distance                                  ║
╚════════════════════════════════════════════════════════════════════════╝
```

**Link:** [Problem](../Problems/Binary_Search/Koko_Eating_Bananas.md)

---

## Example 3: Find Minimum in Rotated Sorted Array (LC 153)

```cpp
int findMin(vector<int>& nums) {
    int lo = 0, hi = nums.size() - 1;
    
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        
        if (nums[mid] > nums[hi]) {
            // min is in right half (after rotation point)
            lo = mid + 1;
        } else {
            // min is in left half (including mid)
            hi = mid;
        }
    }
    
    return nums[lo];
}
```

**Why compare with `nums[hi]` not `nums[lo]`?**
- If we compare with `nums[lo]`: in an unrotated array, `nums[mid] >= nums[lo]` is always true, gives no info about which half to search.
- Comparing with `nums[hi]` always tells us which half the minimum is in.

**Link:** [Problem](../Problems/Binary_Search/Find_Min_Rotated.md)

---

## Example 4: Median of Two Sorted Arrays (LC 4) — Partition Binary Search

**Problem:** Find median of two sorted arrays in O(log(min(m,n))).

**Key insight:** Binary search on the partition position of the smaller array.

```cpp
double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
    // Ensure nums1 is the smaller array
    if (nums1.size() > nums2.size()) swap(nums1, nums2);
    
    int m = nums1.size(), n = nums2.size();
    int lo = 0, hi = m;  // partition position in nums1
    
    while (lo <= hi) {
        int i = lo + (hi - lo) / 2;     // partition in nums1
        int j = (m + n + 1) / 2 - i;     // partition in nums2
        
        int maxLeft1 = (i == 0) ? INT_MIN : nums1[i - 1];
        int minRight1 = (i == m) ? INT_MAX : nums1[i];
        int maxLeft2 = (j == 0) ? INT_MIN : nums2[j - 1];
        int minRight2 = (j == n) ? INT_MAX : nums2[j];
        
        if (maxLeft1 <= minRight2 && maxLeft2 <= minRight1) {
            // Found correct partition
            if ((m + n) % 2 == 0) {
                return (max(maxLeft1, maxLeft2) + min(minRight1, minRight2)) / 2.0;
            } else {
                return max(maxLeft1, maxLeft2);
            }
        } else if (maxLeft1 > minRight2) {
            hi = i - 1;  // move partition left in nums1
        } else {
            lo = i + 1;  // move partition right in nums1
        }
    }
    
    return 0.0;  // shouldn't reach here
}
```

**Link:** [Problem](../Problems/Binary_Search/Median_Two_Sorted_Arrays.md)

---

## Example 5: Split Array Largest Sum (LC 410) — Binary Search on Answer

**Problem:** Split array into m subarrays, minimize the largest sum.

```cpp
int splitArray(vector<int>& nums, int m) {
    // Answer range: [max element, total sum]
    int lo = *max_element(nums.begin(), nums.end());
    int hi = accumulate(nums.begin(), nums.end(), 0);
    
    // Predicate: can we split into ≤ m subarrays each with sum ≤ maxSum?
    auto canSplit = [&](int maxSum) -> bool {
        int splits = 1, currentSum = 0;
        for (int num : nums) {
            if (currentSum + num > maxSum) {
                splits++;
                currentSum = num;
            } else {
                currentSum += num;
            }
        }
        return splits <= m;
    };
    
    // Find FIRST maxSum where canSplit is true
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canSplit(mid)) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    
    return lo;
}
```

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Integer overflow in `(left + right) / 2` | Use `left + (right - left) / 2` |
| Infinite loop in "Find Last True" | Use `mid = lo + (hi - lo + 1) / 2` |
| Off-by-one: `left <= right` vs `left < right` | `<=` for Template 1, `<` for Templates 2/3 |
| Wrong comparison for rotated array | Compare with `nums[hi]` not `nums[lo]` |
| Forgetting edge case: empty array | Check before starting |

---

## Problem List for Binary Search

| Problem | Type | Key Idea | Link |
|---------|------|----------|------|
| Search in Rotated Array | Modified search | One half always sorted | [Problem](../Problems/Binary_Search/Search_Rotated_Array.md) |
| Find Min in Rotated | Find boundary | Compare with right end | [Problem](../Problems/Binary_Search/Find_Min_Rotated.md) |
| Koko Eating Bananas | Search on answer | Min speed to finish in time | [Problem](../Problems/Binary_Search/Koko_Eating_Bananas.md) |
| Split Array Largest Sum | Search on answer | Min largest subarray sum | [Problem](../Problems/Binary_Search/Split_Array_Largest_Sum.md) |
| Median of Two Sorted | Partition search | Binary search on partition | [Problem](../Problems/Binary_Search/Median_Two_Sorted_Arrays.md) |
| Search 2D Matrix | Standard | Flatten to 1D index | [Problem](../Problems/Binary_Search/Search_2D_Matrix.md) |
| Find Peak Element | Modified | Compare mid with mid+1 | [Problem](../Problems/Binary_Search/Find_Peak_Element.md) |
| Time Based Key-Value Store | Upper bound | Last timestamp ≤ given | [Problem](../Problems/Binary_Search/Time_Based_KV_Store.md) |
| Capacity to Ship Packages | Search on answer | Min capacity for D days | [Problem](../Problems/Binary_Search/Capacity_Ship_Packages.md) |
