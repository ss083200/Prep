# Google — Arrays & Strings (20 Problems)

---

## Problem 1: Two Sum (LC #1) ⭐⭐⭐⭐⭐

**Frequency:** Asked in almost every Google phone screen as warm-up

### Problem
Given array and target, return indices of two numbers summing to target.

### Why Google Asks This
They want to see: Do you jump to O(N²) or immediately think HashMap? It's a filter.

### Intuition
> "For each number x, I need (target - x). If I've ALREADY seen (target-x), I have my pair. HashMap stores what we've already seen."

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> seen;  // value → index
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if (seen.count(complement)) return {seen[complement], i};
        seen[nums[i]] = i;
    }
    return {};
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

**Follow-up:** What if array is sorted? → Two pointers O(N) time O(1) space.

---

## Problem 2: Longest Substring Without Repeating Characters (LC #3) ⭐⭐⭐⭐⭐

**Frequency:** Top 3 most asked at Google

### Problem
Find length of longest substring without repeating characters.

### Intuition
> "Sliding window: expand right. When duplicate found, JUMP left pointer past the previous occurrence. HashMap tracks last index of each character."

```
╔════════════════════════════════════════════════════════════════╗
║  s = "abcabcbb"                                               ║
║                                                               ║
║  [a b c] a b c b b     window "abc" len=3, map: {a:0,b:1,c:2}║
║  a [b c a] b c b b     'a' at idx 0, left JUMPS to 1         ║
║  a b [c a b] c b b     'b' at idx 1, left JUMPS to 2         ║
║  a b c [a b c] b b     'c' at idx 2, left JUMPS to 3         ║
║                                                               ║
║  KEY: left = max(left, lastSeen[char] + 1)                   ║
║  "max" handles stale entries (chars before current left)      ║
╚════════════════════════════════════════════════════════════════╝
```

```cpp
int lengthOfLongestSubstring(string s) {
    unordered_map<char, int> lastSeen;
    int left = 0, maxLen = 0;
    
    for (int right = 0; right < s.size(); right++) {
        if (lastSeen.count(s[right]) && lastSeen[s[right]] >= left)
            left = lastSeen[s[right]] + 1;  // Jump past duplicate
        lastSeen[s[right]] = right;
        maxLen = max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

| Time | Space |
|------|-------|
| O(N) | O(min(N, charset)) |

**Follow-up:** At most K distinct characters? → Sliding window with freq map, shrink when distinct > K.

---

## Problem 3: 3Sum (LC #15) ⭐⭐⭐⭐⭐

**Frequency:** Very common, tests duplicate handling

### Problem
Find all unique triplets summing to zero.

**Example:**
```
Input:  [-1, 0, 1, 2, -1, -4]
Output: [[-1,-1,2], [-1,0,1]]
```

### Approach 1: Brute Force O(N³)
> "Check all triplets. Use set to avoid duplicates."
```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    set<vector<int>> result;
    sort(nums.begin(), nums.end());
    int n = nums.size();
    for (int i = 0; i < n-2; i++)
        for (int j = i+1; j < n-1; j++)
            for (int k = j+1; k < n; k++)
                if (nums[i]+nums[j]+nums[k] == 0)
                    result.insert({nums[i], nums[j], nums[k]});
    return vector<vector<int>>(result.begin(), result.end());
}
```

### Approach 2: Sort + Two Pointers O(N²) ⭐
> "Sort + fix one element + two pointers on rest. The KEY challenge: skipping duplicates at ALL levels."

```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    
    for (int i = 0; i < (int)nums.size() - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue;  // Skip dup i
        if (nums[i] > 0) break;  // Optimization: can't sum to 0
        
        int lo = i + 1, hi = nums.size() - 1;
        while (lo < hi) {
            int sum = nums[i] + nums[lo] + nums[hi];
            if (sum < 0) lo++;
            else if (sum > 0) hi--;
            else {
                result.push_back({nums[i], nums[lo], nums[hi]});
                while (lo < hi && nums[lo] == nums[lo+1]) lo++;
                while (lo < hi && nums[hi] == nums[hi-1]) hi--;
                lo++; hi--;
            }
        }
    }
    return result;
}
```

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(N³) | O(1) |
| Sort + Two Pointers | O(N²) | O(1) ⭐ |

**Similar:** 4Sum (LC #18), 3Sum Closest (LC #16)

---

## Problem 4: Trapping Rain Water (LC #42) ⭐⭐⭐⭐⭐

**Frequency:** Google LOVES this — tests multiple approaches

### Intuition
> "Water at position i = min(maxLeft, maxRight) - height[i]. Two pointers: process the shorter side (it's the bottleneck)."

```
╔═══════════════════════════════════════════════════════════════╗
║  WHY two pointers works:                                      ║
║                                                               ║
║  If height[left] < height[right]:                            ║
║    → We KNOW the water at 'left' is bounded by leftMax       ║
║    → Because somewhere to the right there's something taller  ║
║    → So water[left] = leftMax - height[left]                 ║
║                                                               ║
║  If height[right] <= height[left]:                           ║
║    → Same logic mirrored for right side                       ║
╚═══════════════════════════════════════════════════════════════╝
```

```cpp
int trap(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int leftMax = 0, rightMax = 0, water = 0;
    
    while (left < right) {
        if (height[left] < height[right]) {
            leftMax = max(leftMax, height[left]);
            water += leftMax - height[left];
            left++;
        } else {
            rightMax = max(rightMax, height[right]);
            water += rightMax - height[right];
            right--;
        }
    }
    return water;
}
```

| Approach | Time | Space |
|----------|------|-------|
| Two Pointers | O(N) | O(1) ⭐ |
| Prefix/Suffix arrays | O(N) | O(N) |
| Monotonic Stack | O(N) | O(N) |

---

## Problem 5: Next Permutation (LC #31) ⭐⭐⭐⭐

**Frequency:** Common at Google — tests algorithmic thinking

### Intuition
> "Find the rightmost 'ascending' pair (where nums[i] < nums[i+1]). This is the 'pivot'. Swap it with the smallest element larger than it to its right. Reverse the suffix to get the smallest arrangement."

```
╔══════════════════════════════════════════════════════════════╗
║  nums = [1, 2, 3] → [1, 3, 2]                              ║
║  nums = [3, 2, 1] → [1, 2, 3]  (wrap around)              ║
║  nums = [1, 5, 8, 4, 7, 6, 5, 3, 1]                       ║
║                                                              ║
║  Step 1: Find pivot: scan right→left for i where nums[i]<nums[i+1] ║
║          i=3 (nums[3]=4 < nums[4]=7)                       ║
║  Step 2: Find smallest element > 4 to right of i           ║
║          j=6 (nums[6]=5 > 4)                               ║
║  Step 3: Swap → [1, 5, 8, 5, 7, 6, 4, 3, 1]              ║
║  Step 4: Reverse after i → [1, 5, 8, 5, 1, 3, 4, 6, 7]   ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
void nextPermutation(vector<int>& nums) {
    int n = nums.size(), i = n - 2;
    while (i >= 0 && nums[i] >= nums[i + 1]) i--;  // Find pivot
    
    if (i >= 0) {
        int j = n - 1;
        while (nums[j] <= nums[i]) j--;  // Find swap target
        swap(nums[i], nums[j]);
    }
    reverse(nums.begin() + i + 1, nums.end());  // Reverse suffix
}
```

| Time: O(N) | Space: O(1) |

---

## Problem 6: Product of Array Except Self (LC #238) ⭐⭐⭐⭐

### Intuition
> "answer[i] = prefix product (everything left) × suffix product (everything right). Single pass left, single pass right, no division needed."

```cpp
vector<int> productExceptSelf(vector<int>& nums) {
    int n = nums.size();
    vector<int> ans(n, 1);
    int prefix = 1, suffix = 1;
    
    for (int i = 0; i < n; i++) { ans[i] *= prefix; prefix *= nums[i]; }
    for (int i = n-1; i >= 0; i--) { ans[i] *= suffix; suffix *= nums[i]; }
    return ans;
}
```

| Time: O(N) | Space: O(1) extra |

---

## Problem 7: Container With Most Water (LC #11) ⭐⭐⭐⭐

### Intuition
> "Area = min(left, right) × width. Start with max width. Move the SHORTER pointer — moving the taller one can never increase area (shorter still limits height, width shrinks)."

```cpp
int maxArea(vector<int>& height) {
    int left = 0, right = height.size() - 1, maxWater = 0;
    while (left < right) {
        maxWater = max(maxWater, min(height[left], height[right]) * (right - left));
        if (height[left] < height[right]) left++;
        else right--;
    }
    return maxWater;
}
```

---

## Problem 8: Longest Consecutive Sequence (LC #128) ⭐⭐⭐⭐

### Intuition
> "HashSet. For each number, only start counting if (num-1) NOT in set — it's a sequence START. Count forward."

```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_set<int> s(nums.begin(), nums.end());
    int maxLen = 0;
    for (int num : s) {
        if (!s.count(num - 1)) {  // Sequence start
            int len = 1;
            while (s.count(num + len)) len++;
            maxLen = max(maxLen, len);
        }
    }
    return maxLen;
}
```

| Time: O(N) | Space: O(N) |

---

## Problem 9: Group Anagrams (LC #49) ⭐⭐⭐⭐

### Intuition
> "Sorted string as key OR character count string as key. Group by same key."

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> groups;
    for (auto& s : strs) {
        string key = s;
        sort(key.begin(), key.end());
        groups[key].push_back(s);
    }
    vector<vector<string>> result;
    for (auto& [k, v] : groups) result.push_back(move(v));
    return result;
}
```

---

## Problem 10: Valid Parentheses (LC #20) ⭐⭐⭐

**Google warm-up question** — tests basic stack understanding.

```cpp
bool isValid(string s) {
    stack<char> st;
    for (char c : s) {
        if (c == '(' || c == '{' || c == '[') st.push(c);
        else {
            if (st.empty()) return false;
            if (c == ')' && st.top() != '(') return false;
            if (c == '}' && st.top() != '{') return false;
            if (c == ']' && st.top() != '[') return false;
            st.pop();
        }
    }
    return st.empty();
}
```

---

## Problem 11: Multiply Strings (LC #43) ⭐⭐⭐⭐

### Intuition
> "Grade school multiplication: digit i × digit j contributes to position [i+j, i+j+1] in result."

```cpp
string multiply(string num1, string num2) {
    int m = num1.size(), n = num2.size();
    vector<int> result(m + n, 0);
    
    for (int i = m-1; i >= 0; i--) {
        for (int j = n-1; j >= 0; j--) {
            int mul = (num1[i]-'0') * (num2[j]-'0');
            int p1 = i+j, p2 = i+j+1;
            int sum = mul + result[p2];
            result[p2] = sum % 10;
            result[p1] += sum / 10;
        }
    }
    string str;
    for (int d : result) if (!(str.empty() && d == 0)) str += to_string(d);
    return str.empty() ? "0" : str;
}
```

---

## Problem 12: Longest Palindromic Substring (LC #5) ⭐⭐⭐⭐

### Intuition
> "Expand around center. Each position = potential center (odd) or gap between positions = center (even). O(N²) is the expected answer at Google."

```cpp
string longestPalindrome(string s) {
    int start = 0, maxLen = 1;
    auto expand = [&](int l, int r) {
        while (l >= 0 && r < s.size() && s[l] == s[r]) { l--; r++; }
        if (r - l - 1 > maxLen) { maxLen = r - l - 1; start = l + 1; }
    };
    for (int i = 0; i < s.size(); i++) {
        expand(i, i);     // Odd length
        expand(i, i+1);   // Even length
    }
    return s.substr(start, maxLen);
}
```

---

## Problem 13: Integer to English Words (LC #273) ⭐⭐⭐⭐

**Frequently asked at Google** — tests clean code and edge cases.

```cpp
class Solution {
    vector<string> below20 = {"","One","Two","Three","Four","Five","Six","Seven",
        "Eight","Nine","Ten","Eleven","Twelve","Thirteen","Fourteen","Fifteen",
        "Sixteen","Seventeen","Eighteen","Nineteen"};
    vector<string> tens = {"","","Twenty","Thirty","Forty","Fifty","Sixty","Seventy","Eighty","Ninety"};
    
    string helper(int num) {
        if (num == 0) return "";
        if (num < 20) return below20[num] + " ";
        if (num < 100) return tens[num/10] + " " + helper(num % 10);
        if (num < 1000) return below20[num/100] + " Hundred " + helper(num % 100);
        if (num < 1000000) return helper(num/1000) + "Thousand " + helper(num % 1000);
        if (num < 1000000000) return helper(num/1000000) + "Million " + helper(num % 1000000);
        return helper(num/1000000000) + "Billion " + helper(num % 1000000000);
    }
public:
    string numberToWords(int num) {
        if (num == 0) return "Zero";
        string result = helper(num);
        while (result.back() == ' ') result.pop_back();
        return result;
    }
};
```

---

## Problem 14: Spiral Matrix (LC #54) ⭐⭐⭐

```cpp
vector<int> spiralOrder(vector<vector<int>>& matrix) {
    vector<int> result;
    int top = 0, bottom = matrix.size()-1, left = 0, right = matrix[0].size()-1;
    while (top <= bottom && left <= right) {
        for (int i = left; i <= right; i++) result.push_back(matrix[top][i]); top++;
        for (int i = top; i <= bottom; i++) result.push_back(matrix[i][right]); right--;
        if (top <= bottom) { for (int i = right; i >= left; i--) result.push_back(matrix[bottom][i]); bottom--; }
        if (left <= right) { for (int i = bottom; i >= top; i--) result.push_back(matrix[i][left]); left++; }
    }
    return result;
}
```

---

## Problem 15: Subarray Sum Equals K (LC #560) ⭐⭐⭐⭐

### Intuition
> "If prefix[j] - prefix[i] = k, subarray (i,j] sums to k. Store prefix sum frequencies in a map. For each j, count how many previous prefix sums equal (currentSum - k)."

```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> prefixCount;
    prefixCount[0] = 1;
    int sum = 0, count = 0;
    for (int num : nums) {
        sum += num;
        count += prefixCount[sum - k];
        prefixCount[sum]++;
    }
    return count;
}
```

---

## Problem 16: Maximum Subarray (LC #53) — Kadane's ⭐⭐⭐

```cpp
int maxSubArray(vector<int>& nums) {
    int curr = nums[0], best = nums[0];
    for (int i = 1; i < nums.size(); i++) {
        curr = max(nums[i], curr + nums[i]);  // Extend or restart
        best = max(best, curr);
    }
    return best;
}
```

---

## Problem 17: Minimum Remove to Make Valid Parentheses (LC #1249) ⭐⭐⭐⭐

**Very frequent at Google 2024-2025**

```cpp
string minRemoveToMakeValid(string s) {
    stack<int> st;
    unordered_set<int> toRemove;
    
    for (int i = 0; i < s.size(); i++) {
        if (s[i] == '(') st.push(i);
        else if (s[i] == ')') {
            if (st.empty()) toRemove.insert(i);
            else st.pop();
        }
    }
    while (!st.empty()) { toRemove.insert(st.top()); st.pop(); }
    
    string result;
    for (int i = 0; i < s.size(); i++)
        if (!toRemove.count(i)) result += s[i];
    return result;
}
```

---

## Problem 18: Encode and Decode Strings (LC #271) ⭐⭐⭐⭐

**Google-specific question — not on free LeetCode**

### Intuition
> "Prefix each string with its length + a delimiter. This handles ANY character in the string."

```cpp
string encode(vector<string>& strs) {
    string encoded;
    for (auto& s : strs) encoded += to_string(s.size()) + '#' + s;
    return encoded;
}

vector<string> decode(string s) {
    vector<string> result;
    int i = 0;
    while (i < s.size()) {
        int j = s.find('#', i);
        int len = stoi(s.substr(i, j - i));
        result.push_back(s.substr(j + 1, len));
        i = j + 1 + len;
    }
    return result;
}
```

---

## Problem 19: Rotate Image (LC #48) ⭐⭐⭐

### Intuition: Transpose + Reverse rows = 90° clockwise

```cpp
void rotate(vector<vector<int>>& matrix) {
    int n = matrix.size();
    for (int i = 0; i < n; i++)
        for (int j = i+1; j < n; j++)
            swap(matrix[i][j], matrix[j][i]);
    for (auto& row : matrix) reverse(row.begin(), row.end());
}
```

---

## Problem 20: License Key Formatting (LC #482) ⭐⭐⭐

**Google warm-up** — tests string manipulation.

```cpp
string licenseKeyFormatting(string s, int k) {
    string clean;
    for (char c : s) if (c != '-') clean += toupper(c);
    
    int first = clean.size() % k;
    string result = clean.substr(0, first);
    for (int i = first; i < clean.size(); i += k) {
        if (!result.empty()) result += '-';
        result += clean.substr(i, k);
    }
    return result;
}
```
