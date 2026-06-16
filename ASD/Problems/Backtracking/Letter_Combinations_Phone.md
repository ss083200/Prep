# Letter Combinations of a Phone Number — LC #17

**Pattern:** Multi-branch Backtracking  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)

---

## Problem Statement

Given a string of digits 2-9, return all possible letter combinations that the number could represent (phone keypad mapping).

### Examples

```
Input: digits = "23"
Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]

Input: digits = ""   Output: []
```

---

## 🔑 Hook
> "Each digit maps to 3-4 letters. Multi-branch tree: for each digit, branch on all its letters. Total combinations = product of letter counts."

---

## Approach 1 — Iterative (Queue/BFS-like) — O(4^N × N)

Build combinations iteratively. Start with existing combos, append each letter for next digit.

```cpp
vector<string> letterCombinations(string digits) {
    if (digits.empty()) return {};
    
    vector<string> mapping = {"","","abc","def","ghi","jkl","mno","pqrs","tuv","wxyz"};
    vector<string> result = {""};
    
    for (char d : digits) {
        vector<string> next;
        for (auto& combo : result) {
            for (char c : mapping[d - '0']) {
                next.push_back(combo + c);
            }
        }
        result = next;
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(4^N × N) | O(4^N × N) storing results |

---

## Approach 2 — Backtracking/DFS — O(4^N × N) ⭐

```cpp
vector<string> letterCombinations(string digits) {
    if (digits.empty()) return {};
    
    vector<string> mapping = {"","","abc","def","ghi","jkl","mno","pqrs","tuv","wxyz"};
    vector<string> result;
    string current;
    
    function<void(int)> backtrack = [&](int idx) {
        if (idx == digits.size()) {
            result.push_back(current);
            return;
        }
        
        for (char c : mapping[digits[idx] - '0']) {
            current.push_back(c);
            backtrack(idx + 1);
            current.pop_back();
        }
    };
    
    backtrack(0);
    return result;
}
```

| Time | Space |
|------|-------|
| O(4^N × N) | O(N) recursion depth |

---

## Visual Dry Run — digits="23"

```
backtrack(0): digit='2' → letters "abc"
  'a' → backtrack(1): digit='3' → letters "def"
    'd' → backtrack(2): result += "ad"
    'e' → backtrack(2): result += "ae"
    'f' → backtrack(2): result += "af"
  'b' → backtrack(1):
    'd' → "bd", 'e' → "be", 'f' → "bf"
  'c' → backtrack(1):
    'd' → "cd", 'e' → "ce", 'f' → "cf"
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Iterative | O(4^N × N) | O(4^N × N) | Simple but more memory |
| Backtracking | O(4^N × N) | O(N) extra | Standard interview answer |

---

## Similar Problems
- [Generate Parentheses (LC #22)](https://leetcode.com/problems/generate-parentheses/)
- [Combination Sum (LC #39)](https://leetcode.com/problems/combination-sum/)

## Related Patterns
- [Backtracking Subsets/Perms](../../Patterns/33_Backtracking_Subsets_Perms.md)
