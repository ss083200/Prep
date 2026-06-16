# Next Greater Element — LC #496 / #503

**Pattern:** Monotonic Stack  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta  
**Link:** [LC #496](https://leetcode.com/problems/next-greater-element-i/) / [LC #503](https://leetcode.com/problems/next-greater-element-ii/)

---

## Problem Statement

### Variant 1 — Next Greater Element I (LC #496)
The next greater element of some element `x` in an array is the first greater element that is to the right of `x` in the same array. Given two arrays `nums1` (subset of `nums2`) and `nums2`, for each element in `nums1`, find the next greater element in `nums2`. Return -1 if it doesn't exist.

### Variant 2 — Next Greater Element II (LC #503)
Given a **circular** array, find the next greater element for each position. The search wraps around.

### Examples

**LC 496:**
```
Input:  nums1 = [4,1,2], nums2 = [1,3,4,2]
Output: [-1,3,-1]
Explanation: 
  4 → no next greater in nums2 → -1
  1 → next greater after 1 in nums2 is 3 → 3
  2 → no next greater after 2 in nums2 → -1
```

**LC 503:**
```
Input:  nums = [1,2,1]
Output: [2,-1,2]
Explanation: (circular) 
  nums[0]=1 → next greater = 2
  nums[1]=2 → no greater even wrapping → -1
  nums[2]=1 → wraps to nums[0]=1? No. nums[1]=2 ✓ → 2
```

### Constraints
- `1 <= nums.length <= 10^4` (496) / `10^4` (503)
- `-10^9 <= nums[i] <= 10^9`

---

## Intuition

> **🔑 Hook: "Traverse RIGHT to LEFT, maintain a decreasing stack = the stack top is always your next greater element."**

Two traversal directions work:
1. **Left to Right:** Push indices; when you find something greater, pop and assign (like Daily Temperatures)
2. **Right to Left:** Stack maintains "candidates" for next greater; pop anything smaller than current (they'll never be an answer for anyone to the left); stack top = answer

```
╔════════════════════════════════════════════════════════════════════╗
║  RIGHT-TO-LEFT APPROACH (conceptually cleaner for NGE)            ║
╠════════════════════════════════════════════════════════════════════╣
║                                                                    ║
║  nums2 = [1, 3, 4, 2]                                            ║
║                                                                    ║
║  i=3, val=2:  stack empty → NGE[2] = -1.  Push 2.               ║
║    stack: [2]                                                      ║
║                                                                    ║
║  i=2, val=4:  4 > 2 → pop 2 (useless, 4 blocks it)              ║
║    stack empty → NGE[4] = -1.  Push 4.                            ║
║    stack: [4]                                                      ║
║                                                                    ║
║  i=1, val=3:  3 < 4 → stack top IS the answer                   ║
║    NGE[3] = 4.  Push 3.                                           ║
║    stack: [4, 3]                                                   ║
║                                                                    ║
║  i=0, val=1:  1 < 3 → stack top IS the answer                   ║
║    NGE[1] = 3.  Push 1.                                           ║
║    stack: [4, 3, 1]                                                ║
║                                                                    ║
║  NGE map: {1→3, 3→4, 4→-1, 2→-1}                                ║
║  For nums1 = [4,1,2]: [-1, 3, -1] ✓                             ║
║                                                                    ║
╚════════════════════════════════════════════════════════════════════╝
```

### Circular Array (LC 503)

For circular traversal, iterate `2*n` times using `i % n`:

```
nums = [1, 2, 1]  (n=3)

Iterate i = 5,4,3,2,1,0 (right to left, two passes)

i=5 (idx=2, val=1): stack empty → ans[2]=-1, push 1. stack:[1]
i=4 (idx=1, val=2): 2>1 → pop. empty → ans[1]=-1, push 2. stack:[2]
i=3 (idx=0, val=1): 1<2 → ans[0]=2, push 1. stack:[2,1]
--- second pass (actual answers) ---
i=2 (idx=2, val=1): 1=1 pop. 1<2 → ans[2]=2. push 1. stack:[2,1]
i=1 (idx=1, val=2): pop 1. 2=2 → pop. empty → ans[1]=-1. push 2. [2]
i=0 (idx=0, val=1): 1<2 → ans[0]=2. push 1. [2,1]

Result: [2, -1, 2] ✓
```

---

## Solution — LC 496 (HashMap + Monotonic Stack)

```cpp
vector<int> nextGreaterElement(vector<int>& nums1, vector<int>& nums2) {
    unordered_map<int, int> nge;  // value → its next greater element
    stack<int> st;                // Decreasing stack (stores values)
    
    // Process nums2 right to left
    for (int i = nums2.size() - 1; i >= 0; i--) {
        // Pop elements smaller than current (they can never be NGE for anyone to the left)
        while (!st.empty() && st.top() <= nums2[i]) {
            st.pop();
        }
        // Stack top (if exists) is the next greater element
        nge[nums2[i]] = st.empty() ? -1 : st.top();
        st.push(nums2[i]);
    }
    
    // Look up answers for nums1
    vector<int> ans;
    for (int x : nums1) {
        ans.push_back(nge[x]);
    }
    return ans;
}
```

## Solution — LC 503 (Circular — iterate 2N)

```cpp
vector<int> nextGreaterElements(vector<int>& nums) {
    int n = nums.size();
    vector<int> ans(n, -1);
    stack<int> st;  // Stack of indices
    
    // Iterate 2*n to handle circular (only assign for i < n)
    for (int i = 2 * n - 1; i >= 0; i--) {
        int idx = i % n;
        
        // Pop anything <= current (can't be NGE for anyone to the left)
        while (!st.empty() && nums[st.top()] <= nums[idx]) {
            st.pop();
        }
        
        // Only record answer in first pass (i < n)
        if (i < n) {
            ans[idx] = st.empty() ? -1 : nums[st.top()];
        }
        
        st.push(idx);
    }
    
    return ans;
}
```

---

## Dry Run — LC 496

```
nums1 = [4,1,2], nums2 = [1,3,4,2]

Processing nums2 right to left:
┌────────────────────────────────────────────────┐
│ i=3, val=2:  stack empty → nge[2]=-1, push 2  │
│   stack: [2]                                    │
│                                                  │
│ i=2, val=4:  4>2 → pop 2. empty → nge[4]=-1   │
│   push 4. stack: [4]                            │
│                                                  │
│ i=1, val=3:  3<4 → nge[3]=4, push 3           │
│   stack: [4, 3]                                 │
│                                                  │
│ i=0, val=1:  1<3 → nge[1]=3, push 1           │
│   stack: [4, 3, 1]                              │
│                                                  │
│ Map: {2→-1, 4→-1, 3→4, 1→3}                   │
│                                                  │
│ nums1=[4,1,2] → [-1, 3, -1] ✓                 │
└────────────────────────────────────────────────┘
```

---

## Complexity

| Variant | Time | Space | Notes |
|---------|------|-------|-------|
| LC 496 | O(M+N) | O(N) | M=len(nums1), N=len(nums2) |
| LC 503 | O(N) | O(N) | 2N iterations but amortized O(N) |

---

## Similar Problems
- [Daily Temperatures (LC #739)](https://leetcode.com/problems/daily-temperatures/)
- [Online Stock Span (LC #901)](https://leetcode.com/problems/online-stock-span/)
- [Next Greater Node In Linked List (LC #1019)](https://leetcode.com/problems/next-greater-node-in-linked-list/)

## Related Patterns
- [Monotonic Stack](../../Patterns/11_Monotonic_Stack.md)
