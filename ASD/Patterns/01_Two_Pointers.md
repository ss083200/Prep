# 01 — Two Pointers

> **Recognize me when:** the input is a **sorted array/string** (or can be sorted), and you're looking for a **pair/triplet** that meets a condition, comparing elements from **two ends**, or partitioning in place. Brute force is O(n²) nested loops; two pointers collapses it to O(n).

---

## The Idea

Maintain two indices that move toward each other (opposite ends) or in the same direction, eliminating a whole dimension of the brute-force search.

```mermaid
flowchart LR
    subgraph Opposite["Opposite-ends (sorted)"]
    L["left →"] -.-> R["← right"]
    end
    note["Move the pointer that can improve the result;<br/>each element visited once → O(n)."]
```

### Two flavors

| Flavor | Movement | Typical use |
|---|---|---|
| Opposite ends | `left++`, `right--` | 2-sum sorted, container water, palindrome check, reverse |
| Same direction | slow + fast | dedup in place, move zeroes, partition |

---

## Template

```cpp
// Opposite-ends: find a pair summing to target in a SORTED array
vector<int> twoSumSorted(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;

    while (left < right) {
        int currentSum = nums[left] + nums[right];

        if (currentSum == target) {
            return {left, right};
        } else if (currentSum < target) {
            left++;   // need a bigger sum → move left pointer up
        } else {
            right--;  // need a smaller sum → move right pointer down
        }
    }

    return {-1, -1};  // no pair found
}
```

```mermaid
flowchart TD
    Start["l=0, r=n-1"] --> C{"a[l]+a[r] vs target"}
    C -->|"== target"| Found["return {l,r}"]
    C -->|"< target"| Inc["l++ (increase sum)"]
    C -->|"> target"| Dec["r-- (decrease sum)"]
    Inc --> C
    Dec --> C
```

**Why it's correct:** in a sorted array, if `a[l]+a[r]` is too small, no pair using `l` and anything `< r` can be larger, so `l` is safe to advance. Symmetric argument for `r`.

---

## Worked Example — Container With Most Water (LC #11)

Maximize `min(height[l], height[r]) * (r - l)`.

```cpp
int maxArea(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int bestArea = 0;

    while (left < right) {
        int currentArea = min(height[left], height[right]) * (right - left);
        bestArea = max(bestArea, currentArea);

        // Move the SHORTER wall inward — moving the taller one can never help
        if (height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }

    return bestArea;
}
```

> **Key insight:** moving the taller wall can never increase the area (width shrinks, height capped by the shorter wall). Always move the shorter one — that's the only move with upside.

---

## Recognition Signals

- "Find two/three elements that sum to..." → two pointers (after sort) or hashing.
- "Is it a palindrome?" / "reverse in place" → opposite ends.
- "Remove duplicates / move zeroes / partition" → slow-fast same direction.
- "Container / trapping water / shortest distance" → opposite ends greedy.
- Array is **sorted** or sorting doesn't lose information.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Valid Palindrome (LC #125) | Easy | Opposite ends |
| Two Sum II – Sorted (LC #167) | Easy | Opposite ends |
| Move Zeroes (LC #283) | Easy | Slow-fast |
| Remove Duplicates from Sorted Array (LC #26) | Easy | Slow-fast |
| 3Sum (LC #15) | Medium | Sort + two pointers |
| Container With Most Water (LC #11) | Medium | Opposite ends greedy |
| Sort Colors (LC #75) | Medium | Three pointers (Dutch flag) |
| Trapping Rain Water (LC #42) | Hard | Opposite ends + running max |

---

## Related Files
- Patterns: [Sliding Window](02_Sliding_Window.md), [Dutch National Flag](06_Dutch_National_Flag.md)
- Concepts: [Arrays & Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Two Pointers](../Problems/Two_Pointers/README.md)
