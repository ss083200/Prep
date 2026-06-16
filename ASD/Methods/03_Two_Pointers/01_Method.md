# Two Pointers — The Method

> **When to use:** Reduce O(n²) to O(n) when searching for pairs/triplets in sorted arrays, or when scanning from both ends toward the middle.

---

## The Mental Model

```
╔════════════════════════════════════════════════════════════════════════╗
║  CORE IDEA: Two pointers move toward each other or in the same       ║
║  direction based on a comparison or condition, eliminating large      ║
║  chunks of the search space each step.                                ║
║                                                                        ║
║  Brute force: try all (i, j) pairs → O(n²)                          ║
║  Two pointers: smart movement eliminates half → O(n)                 ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## The Three Patterns

### Pattern 1: Opposite Direction (Converging)

```
[1, 2, 3, 4, 5, 6, 7, 8, 9]
 ↑                          ↑
left                       right
        → converge ←
```

**Use when:** Array is sorted and you need pairs satisfying a condition.

```cpp
// Template: Two Sum in sorted array
int left = 0, right = n - 1;
while (left < right) {
    int sum = arr[left] + arr[right];
    if (sum == target) {
        // found
        break;
    } else if (sum < target) {
        left++;    // need bigger sum → move left forward
    } else {
        right--;   // need smaller sum → move right backward
    }
}
```

### Pattern 2: Same Direction (Fast/Slow)

```
[1, 1, 2, 2, 3, 4, 4, 5]
    ↑     ↑
   slow  fast
   → both move right →
```

**Use when:** Removing duplicates in-place, finding cycle, partitioning.

```cpp
// Template: Remove duplicates in-place
int slow = 0;
for (int fast = 0; fast < n; fast++) {
    if (arr[fast] != arr[slow]) {
        slow++;
        arr[slow] = arr[fast];
    }
}
// arr[0..slow] has unique elements
```

### Pattern 3: Expand from Center

```
[... a b c b a ...]
         ↑
       center
    ← left   right →
```

**Use when:** Palindromes, symmetric structures.

```cpp
// Template: Longest palindromic substring
for (int center = 0; center < n; center++) {
    expand(s, center, center);      // odd-length palindrome
    expand(s, center, center + 1);  // even-length palindrome
}

void expand(string& s, int left, int right) {
    while (left >= 0 && right < s.size() && s[left] == s[right]) {
        left--;
        right++;
    }
    // palindrome is s[left+1 .. right-1]
}
```

---

## Decision Framework

```mermaid
flowchart TD
    A["Need to find pair/triplet in sorted array?"] --> B{"Array sorted<br/>or can sort?"}
    B -->|"Yes, and need pairs with target sum"| C["Pattern 1: Converging<br/>left + right pointers"]
    B -->|"Yes, and need triplets"| D["Fix one, use Pattern 1<br/>for remaining two"]
    A2["Need in-place modification?"] --> E{"Remove duplicates<br/>or partition?"}
    E -->|"Yes"| F["Pattern 2: Fast/Slow<br/>same direction"]
    A3["Need palindrome/symmetric?"] --> G["Pattern 3: Expand<br/>from center"]
    A4["Need cycle detection?"] --> H["Pattern 2: Floyd's<br/>fast=2×slow speed"]
```

---

## Example 1: Three Sum (LC 15) — Fix One + Two Pointers

**Problem:** Find all unique triplets that sum to zero.

```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    
    for (int i = 0; i < (int)nums.size() - 2; i++) {
        // Skip duplicates for first element
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        
        // Two-pointer on remaining array
        int left = i + 1, right = nums.size() - 1;
        int target = -nums[i];
        
        while (left < right) {
            int sum = nums[left] + nums[right];
            if (sum == target) {
                result.push_back({nums[i], nums[left], nums[right]});
                // Skip duplicates
                while (left < right && nums[left] == nums[left + 1]) left++;
                while (left < right && nums[right] == nums[right - 1]) right--;
                left++;
                right--;
            } else if (sum < target) {
                left++;
            } else {
                right--;
            }
        }
    }
    
    return result;
}
```

**Time:** O(n²) — one loop × two-pointer. Without sorting trick it's O(n³).

**Link:** [Problem](../Problems/Two_Pointers/Three_Sum.md) | [Pattern](../Patterns/01_Two_Pointers.md)

---

## Example 2: Container With Most Water (LC 11) — Greedy Convergence

**Problem:** Find two lines forming container with most water.

**Key insight:** Always move the SHORTER line inward. Moving the taller one can never increase area.

```cpp
int maxArea(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int maxWater = 0;
    
    while (left < right) {
        int h = min(height[left], height[right]);
        int w = right - left;
        maxWater = max(maxWater, h * w);
        
        // Move the shorter side — only way to potentially increase height
        if (height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }
    
    return maxWater;
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  WHY move the shorter side?                                           ║
║                                                                        ║
║  Area = min(h[left], h[right]) × (right - left)                     ║
║                                                                        ║
║  Moving ANY pointer: width decreases by 1.                           ║
║  Moving TALLER side: min(h) stays same or decreases → area shrinks. ║
║  Moving SHORTER side: min(h) might increase → area might grow.       ║
║                                                                        ║
║  So moving the shorter side is the only option that could improve.   ║
╚════════════════════════════════════════════════════════════════════════╝
```

**Link:** [Problem](../Problems/Two_Pointers/Container_With_Most_Water.md)

---

## Example 3: Trapping Rain Water (LC 42) — Two Pointers with Max Tracking

**Problem:** How much water is trapped between bars?

**Key insight:** Water at position i = `min(leftMax, rightMax) - height[i]`. Two pointers track running maxes from both sides.

```cpp
int trap(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int leftMax = 0, rightMax = 0;
    int water = 0;
    
    while (left < right) {
        if (height[left] < height[right]) {
            // Left is the bottleneck
            leftMax = max(leftMax, height[left]);
            water += leftMax - height[left];  // water above this bar
            left++;
        } else {
            // Right is the bottleneck
            rightMax = max(rightMax, height[right]);
            water += rightMax - height[right];
            right--;
        }
    }
    
    return water;
}
```

**Link:** [Problem](../Problems/Two_Pointers/Trapping_Rain_Water.md)

---

## Example 4: Remove Duplicates from Sorted Array II (LC 80) — Fast/Slow

**Problem:** Allow at most 2 duplicates in-place.

```cpp
int removeDuplicates(vector<int>& nums) {
    if (nums.size() <= 2) return nums.size();
    
    int slow = 2;  // first 2 elements always kept
    for (int fast = 2; fast < nums.size(); fast++) {
        // Compare with element 2 positions back
        if (nums[fast] != nums[slow - 2]) {
            nums[slow] = nums[fast];
            slow++;
        }
    }
    
    return slow;
}
```

**Generalization:** Allow at most k duplicates → compare `nums[fast] != nums[slow - k]`.

---

## Example 5: Sort Colors (LC 75) — Three-Way Partition (Dutch National Flag)

**Problem:** Sort array containing only 0, 1, 2 in one pass.

```cpp
void sortColors(vector<int>& nums) {
    int low = 0, mid = 0, high = nums.size() - 1;
    
    while (mid <= high) {
        if (nums[mid] == 0) {
            swap(nums[low], nums[mid]);
            low++;
            mid++;
        } else if (nums[mid] == 1) {
            mid++;
        } else {  // nums[mid] == 2
            swap(nums[mid], nums[high]);
            high--;
            // Don't advance mid — swapped element needs checking
        }
    }
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  THREE REGIONS maintained:                                            ║
║                                                                        ║
║  [0..low-1]  = all 0s (red)                                         ║
║  [low..mid-1] = all 1s (white)                                      ║
║  [mid..high] = unprocessed                                           ║
║  [high+1..n-1] = all 2s (blue)                                      ║
║                                                                        ║
║  When mid > high: entire array is partitioned. Done.                 ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## When to Use Two Pointers vs Other Techniques

| Scenario | Two Pointers? | Alternative |
|----------|:---:|-------------|
| Pair with target sum, sorted array | ✓ | Hash map (unsorted) |
| Pair with target sum, unsorted | ✗ | Hash map O(n) |
| Triplet sum | ✓ (sort + fix one) | — |
| Subarray sum (positive nums) | ✓ (same direction) | Prefix sum |
| Subarray sum (with negatives) | ✗ | Prefix sum + hash |
| Palindrome check | ✓ (converge) | — |
| Cycle detection (linked list) | ✓ (fast/slow) | Hash set |
| Merge two sorted arrays | ✓ (same direction) | — |
| Partition array | ✓ (fast/slow) | — |

---

## Problem List for Two Pointers

| Problem | Pattern | Key Idea | Link |
|---------|---------|----------|------|
| Two Sum II | Converging | left + right = target | [Problem](../Problems/Two_Pointers/Two_Sum_II.md) |
| Three Sum | Fix + converging | Sort, skip duplicates | [Problem](../Problems/Two_Pointers/Three_Sum.md) |
| Container With Most Water | Converging | Move shorter side | [Problem](../Problems/Two_Pointers/Container_With_Most_Water.md) |
| Trapping Rain Water | Converging + max | Process shorter side first | [Problem](../Problems/Two_Pointers/Trapping_Rain_Water.md) |
| Remove Duplicates II | Fast/Slow | Compare slow-k | [Problem](../Problems/Two_Pointers/Remove_Duplicates_II.md) |
| Sort Colors | Three pointers | Dutch flag partition | [Problem](../Problems/Two_Pointers/Sort_Colors.md) |
| Linked List Cycle | Fast/Slow | Floyd's algorithm | [Problem](../Problems/Linked_Lists/Linked_List_Cycle.md) |
| Palindrome check | Converging | Compare ends | [Pattern](../Patterns/01_Two_Pointers.md) |
| Merge Sorted Array | Same direction | Compare from end | [Problem](../Problems/Two_Pointers/Merge_Sorted_Array.md) |
