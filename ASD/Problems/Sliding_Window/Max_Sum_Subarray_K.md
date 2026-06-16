# Max Sum Subarray of Size K — GFG

**Pattern:** Fixed Sliding Window  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [GeeksForGeeks](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)

---

## Problem Statement

Given an array of integers `arr[]` and a number `k`, find the maximum sum of a subarray of size `k`.

### Examples

**Example 1:**
```
Input: arr = [100, 200, 300, 400], k = 2
Output: 700
Explanation: arr[2] + arr[3] = 300 + 400 = 700 (maximum sum subarray of size 2).
```

**Example 2:**
```
Input: arr = [1, 4, 2, 10, 23, 3, 1, 0, 20], k = 4
Output: 39
Explanation: Subarray [4, 2, 10, 23] has the maximum sum = 39.
```

**Example 3:**
```
Input: arr = [2, 3], k = 3
Output: -1
Explanation: No subarray of size 3 exists.
```

### Constraints
- `1 <= arr.length <= 10⁵`
- `1 <= arr[i] <= 10⁵`
- `1 <= k <= arr.length`

---

## Intuition

This is the simplest sliding window problem. Instead of recomputing the sum for every window from scratch (O(N×K)), maintain a running sum:
- **Expand:** Add the new element entering the window from the right.
- **Shrink:** Remove the element leaving the window from the left.

The window size is fixed at `k`, so we start computing results once we've seen `k` elements.

---

## Brute Force — O(N×K)

```cpp
int maxSumSubarrayK(vector<int>& arr, int k) {
    int maxSum = INT_MIN;
    for (int i = 0; i <= (int)arr.size() - k; i++) {
        int sum = 0;
        for (int j = i; j < i + k; j++) sum += arr[j];
        maxSum = max(maxSum, sum);
    }
    return maxSum;
}
```

---

## Optimal — O(N) time, O(1) space

```cpp
int maxSumSubarrayK(vector<int>& arr, int k) {
    int sum = 0, maxSum = 0;
    for (int i = 0; i < (int)arr.size(); i++) {
        sum += arr[i];               // expand: add right element
        if (i >= k) sum -= arr[i - k]; // shrink: remove left element
        if (i >= k - 1) maxSum = max(maxSum, sum); // window is full
    }
    return maxSum;
}
```

### Dry Run
```
arr = [1, 4, 2, 10, 23, 3, 1, 0, 20], k = 4

i=0: sum=1
i=1: sum=5
i=2: sum=7
i=3: sum=17, window full → maxSum=17   (window: [1,4,2,10])
i=4: sum=17+23-1=39, maxSum=39          (window: [4,2,10,23])
i=5: sum=39+3-4=38, maxSum=39           (window: [2,10,23,3])
i=6: sum=38+1-2=37, maxSum=39           (window: [10,23,3,1])
i=7: sum=37+0-10=27, maxSum=39          (window: [23,3,1,0])
i=8: sum=27+20-23=24, maxSum=39         (window: [3,1,0,20])

Result: 39 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Brute Force | O(N × K) | O(1) |
| Optimal | O(N) | O(1) |

---

## Similar Problems
- Maximum Average Subarray I (LC #643) — same idea, return average
- Minimum Size Subarray Sum (LC #209) — variable window

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)
