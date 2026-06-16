# Next Permutation / Rotate Array / Spiral Matrix — LC #31 / #189 / #54

**Pattern:** Array Manipulation  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft  

---

## Next Permutation (LC #31)

Find the next lexicographically greater permutation. If last, rearrange to first.

### Core Intuition

> "Find rightmost ascending pair (i, i+1 where nums[i] < nums[i+1]). Swap nums[i] with smallest larger element to its right. Reverse suffix."

```cpp
void nextPermutation(vector<int>& nums) {
    int n = nums.size(), i = n - 2;
    
    // Step 1: Find first decreasing element from right
    while (i >= 0 && nums[i] >= nums[i + 1]) i--;
    
    if (i >= 0) {
        // Step 2: Find smallest element larger than nums[i] to its right
        int j = n - 1;
        while (nums[j] <= nums[i]) j--;
        swap(nums[i], nums[j]);
    }
    
    // Step 3: Reverse suffix (make it smallest possible)
    reverse(nums.begin() + i + 1, nums.end());
}
```

| Time: O(N) | Space: O(1) |

---

## Rotate Array (LC #189)

Rotate array right by `k` steps.

```cpp
void rotate(vector<int>& nums, int k) {
    int n = nums.size();
    k %= n;
    reverse(nums.begin(), nums.end());        // Reverse all
    reverse(nums.begin(), nums.begin() + k);  // Reverse first k
    reverse(nums.begin() + k, nums.end());    // Reverse rest
}
```

| Time: O(N) | Space: O(1) |

---

## Spiral Matrix (LC #54)

```cpp
vector<int> spiralOrder(vector<vector<int>>& matrix) {
    vector<int> result;
    int top = 0, bottom = matrix.size() - 1;
    int left = 0, right = matrix[0].size() - 1;
    
    while (top <= bottom && left <= right) {
        for (int i = left; i <= right; i++) result.push_back(matrix[top][i]);
        top++;
        for (int i = top; i <= bottom; i++) result.push_back(matrix[i][right]);
        right--;
        if (top <= bottom) {
            for (int i = right; i >= left; i--) result.push_back(matrix[bottom][i]);
            bottom--;
        }
        if (left <= right) {
            for (int i = bottom; i >= top; i--) result.push_back(matrix[i][left]);
            left++;
        }
    }
    
    return result;
}
```

| Time: O(M×N) | Space: O(1) |

---

## Set Matrix Zeroes (LC #73)

```cpp
void setZeroes(vector<vector<int>>& matrix) {
    int m = matrix.size(), n = matrix[0].size();
    bool firstRow = false, firstCol = false;
    
    for (int i = 0; i < m; i++) if (matrix[i][0] == 0) firstCol = true;
    for (int j = 0; j < n; j++) if (matrix[0][j] == 0) firstRow = true;
    
    // Use first row/col as markers
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            if (matrix[i][j] == 0) { matrix[i][0] = 0; matrix[0][j] = 0; }
    
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            if (matrix[i][0] == 0 || matrix[0][j] == 0) matrix[i][j] = 0;
    
    if (firstCol) for (int i = 0; i < m; i++) matrix[i][0] = 0;
    if (firstRow) for (int j = 0; j < n; j++) matrix[0][j] = 0;
}
```

| Time: O(M×N) | Space: O(1) |
