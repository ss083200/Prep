# Generate Parentheses — LC #22

**Pattern:** Constraint Backtracking  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta  
**Link:** [LeetCode #22](https://leetcode.com/problems/generate-parentheses/)

---

## Problem Statement

Given `n` pairs of parentheses, generate all valid (well-formed) combinations.

### Examples

```
Input: n = 3
Output: ["((()))","(()())","(())()","()(())","()()()"]

Input: n = 1
Output: ["()"]
```

---

## 🔑 Hook
> "Two rules: (1) can add '(' if open < n, (2) can add ')' if close < open. These constraints naturally prune invalid strings."

---

## Approach 1 — Brute Force (Generate all, filter) — O(2^(2N) × N)

Generate all 2^(2N) strings of length 2N using '(' and ')', then validate each.

```cpp
vector<string> generateParenthesis(int n) {
    vector<string> result;
    
    function<void(string&)> generate = [&](string& s) {
        if (s.size() == 2 * n) {
            if (isValid(s)) result.push_back(s);
            return;
        }
        s.push_back('('); generate(s); s.pop_back();
        s.push_back(')'); generate(s); s.pop_back();
    };
    
    string s;
    generate(s);
    return result;
}

bool isValid(string& s) {
    int balance = 0;
    for (char c : s) {
        if (c == '(') balance++;
        else balance--;
        if (balance < 0) return false;
    }
    return balance == 0;
}
```

| Time | Space |
|------|-------|
| O(2^(2N) × N) | O(N) recursion |

---

## Approach 2 — Backtracking with Constraints — O(4^N / √N) ⭐ OPTIMAL

**Idea:** Only build valid strings. At each position:
- Add `(` if we haven't used all n opens
- Add `)` if closing won't exceed opens (close < open)

```
          ""
         /    
       "("  
      /      \
   "(("      "()"
   / \        |
"(((" "(()  "()(
 |     / \    |
...  ...  ... ...
```

```cpp
vector<string> generateParenthesis(int n) {
    vector<string> result;
    string current;
    
    function<void(int, int)> backtrack = [&](int open, int close) {
        // Base case: used all parentheses
        if (current.size() == 2 * n) {
            result.push_back(current);
            return;
        }
        
        // Can add '(' if we haven't used all n
        if (open < n) {
            current.push_back('(');
            backtrack(open + 1, close);
            current.pop_back();
        }
        
        // Can add ')' if it won't make string invalid
        if (close < open) {
            current.push_back(')');
            backtrack(open, close + 1);
            current.pop_back();
        }
    };
    
    backtrack(0, 0);
    return result;
}
```

| Time | Space |
|------|-------|
| O(4^N / √N) — Catalan number | O(N) recursion depth |

---

## Approach 3 — Iterative DP-like — O(4^N / √N)

**Idea:** Build solutions using previous solutions. `f(n) = "(" + f(i) + ")" + f(n-1-i)` for all valid i.

```cpp
vector<string> generateParenthesis(int n) {
    vector<vector<string>> dp(n + 1);
    dp[0] = {""};
    
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            for (auto& left : dp[j]) {
                for (auto& right : dp[i - 1 - j]) {
                    dp[i].push_back("(" + left + ")" + right);
                }
            }
        }
    }
    
    return dp[n];
}
```

| Time | Space |
|------|-------|
| O(4^N / √N) | O(4^N / √N) storing all results |

---

## Visual Dry Run — n=3

```
backtrack(0, 0): current=""
  add '(' → backtrack(1, 0): current="("
    add '(' → backtrack(2, 0): current="(("
      add '(' → backtrack(3, 0): current="((("
        add ')' → backtrack(3, 1): "((()": 
          add ')' → backtrack(3, 2): "((()"  
            add ')' → backtrack(3, 3): "((()))" ✗ wait...
            
Let me redo: n=2 for clarity
backtrack(0,0): ""
  '(' → backtrack(1,0): "("
    '(' → backtrack(2,0): "(("
      ')' → backtrack(2,1): "(()"
        ')' → backtrack(2,2): "(())" ✓
    ')' → backtrack(1,1): "()"
      '(' → backtrack(2,1): "()(
        ')' → backtrack(2,2): "()()" ✓

Result: ["(())", "()()"]
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(2^(2N) × N) | O(N) | Generate all, validate |
| Backtracking | O(4^N / √N) | O(N) | Prune invalid early |
| DP | O(4^N / √N) | O(4^N / √N) | Build from smaller solutions |

The nth Catalan number ≈ 4^N / (N^(3/2) × √π), which bounds the number of valid parenthesizations.

---

## Similar Problems
- [Valid Parentheses (LC #20)](https://leetcode.com/problems/valid-parentheses/)
- [Longest Valid Parentheses (LC #32)](https://leetcode.com/problems/longest-valid-parentheses/)
- [Remove Invalid Parentheses (LC #301)](https://leetcode.com/problems/remove-invalid-parentheses/)

## Related Patterns
- [Backtracking Subsets/Perms](../../Patterns/33_Backtracking_Subsets_Perms.md)
