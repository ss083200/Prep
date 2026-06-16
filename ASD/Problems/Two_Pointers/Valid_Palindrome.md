# Valid Palindrome — LC #125

**Pattern:** Two Pointers (Opposite)  
**Difficulty:** Easy  
**Companies:** Meta, Amazon  
**Link:** [LeetCode #125](https://leetcode.com/problems/valid-palindrome/)

---

## Problem Statement

A phrase is a **palindrome** if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Alphanumeric characters include letters and numbers.

Given a string `s`, return `true` if it is a palindrome, or `false` otherwise.

### Examples

**Example 1:**
```
Input: s = "A man, a plan, a canal: Panama"
Output: true
Explanation: "amanaplanacanalpanama" is a palindrome.
```

**Example 2:**
```
Input: s = "race a car"
Output: false
Explanation: "raceacar" is not a palindrome.
```

**Example 3:**
```
Input: s = " "
Output: true
Explanation: s is an empty string "" after removing non-alphanumeric characters.
Since an empty string reads the same forward and backward, it is a palindrome.
```

### Constraints
- `1 <= s.length <= 2 * 10⁵`
- `s` consists only of printable ASCII characters.

---

## Intuition

The core idea is simple: a palindrome reads the same forwards and backwards. Since we need to ignore non-alphanumeric characters and case, we have two choices:
1. **Brute Force**: Build a cleaned string, then check if it equals its reverse.
2. **Optimal**: Use two pointers from both ends, skipping invalid characters in-place.

The two-pointer approach avoids allocating a new string entirely.

---

## Brute Force — O(N) time, O(N) space

**Approach:** Filter out non-alphanumeric characters into a new string, then compare with its reverse.

```cpp
bool isPalindrome(string s) {
    string filtered;
    for (char c : s)
        if (isalnum(c)) filtered += tolower(c);
    string rev = filtered;
    reverse(rev.begin(), rev.end());
    return filtered == rev;
}
```

**Why it works:** By building the cleaned version, we reduce it to a straightforward palindrome check. Simple but uses O(N) extra memory.

---

## Optimal — O(N) time, O(1) space

**Approach:** Place a pointer `l` at the start and `r` at the end. Move them inward, skipping non-alphanumeric characters. At each valid pair, compare lowercase versions. If any mismatch → not a palindrome.

```cpp
bool isPalindrome(string s) {
    int l = 0, r = s.size() - 1;
    while (l < r) {
        while (l < r && !isalnum(s[l])) l++;
        while (l < r && !isalnum(s[r])) r--;
        if (tolower(s[l]) != tolower(s[r])) return false;
        l++; r--;
    }
    return true;
}
```

### Dry Run
```
s = "A man, a plan, a canal: Panama"
l=0('A'), r=29('a') → 'a'=='a' ✓ → l=1, r=28
l=1(' ') skip → l=2('m'), r=28('m') → 'm'=='m' ✓
... continues matching until l >= r → return true
```

### Why O(1) space?
We never allocate a new string. We compare characters in-place by index, only storing two integer pointers.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Brute Force | O(N) | O(N) |
| Optimal (Two Pointers) | O(N) | O(1) |

---

## Similar Problems
- Valid Palindrome II (LC #680) — allow deleting at most one character
- Palindrome Linked List (LC #234)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Brute | O(N) | O(N) |
| Optimal | O(N) | O(1) |

---

## Similar Problems
- Valid Palindrome II (LC #680) — allow one deletion
- Palindrome Linked List (LC #234)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
