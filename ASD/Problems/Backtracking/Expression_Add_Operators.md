# Expression Add Operators — LC #282

**Pattern:** Partition + Evaluation Backtracking  
**Difficulty:** Hard  
**Companies:** Meta, Google  
**Link:** [LeetCode #282](https://leetcode.com/problems/expression-add-operators/)

---

## Problem Statement

Given a string `num` of digits and an integer `target`, add binary operators (+, -, *) between digits to reach target. Return all valid expressions.

### Examples

```
Input: num="123", target=6    Output: ["1+2+3","1*2*3"]
Input: num="232", target=8    Output: ["2*3+2","2+3*2"]
Input: num="105", target=5    Output: ["1*0+5","10-5"]
```

---

## 🔑 Hook
> "Partition digits into numbers, insert operators between. Track `prev` operand for multiplication precedence: on `*`, undo previous addition and apply `prev * curr`."

---

## Approach — Backtracking with Multiplication Tracking — O(4^N × N)

**Key insight for `*` precedence:** Maintain `prev` (last operand added/subtracted).
- For `+`: new_eval = eval + num, new_prev = num
- For `-`: new_eval = eval - num, new_prev = -num  
- For `*`: new_eval = eval - prev + prev*num, new_prev = prev*num

```cpp
vector<string> addOperators(string num, int target) {
    vector<string> result;
    string expr;
    
    function<void(int, long, long)> backtrack = [&](int idx, long eval, long prev) {
        if (idx == num.size()) {
            if (eval == target) result.push_back(expr);
            return;
        }
        
        long curr = 0;
        int startLen = expr.size();
        
        for (int i = idx; i < num.size(); i++) {
            // No leading zeros (except "0" itself)
            if (i > idx && num[idx] == '0') break;
            
            curr = curr * 10 + (num[i] - '0');
            string currStr = num.substr(idx, i - idx + 1);
            
            if (idx == 0) {
                // First number: no operator before it
                expr += currStr;
                backtrack(i + 1, curr, curr);
                expr.resize(startLen);
            } else {
                // Try +
                expr += "+" + currStr;
                backtrack(i + 1, eval + curr, curr);
                expr.resize(startLen);
                
                // Try -
                expr += "-" + currStr;
                backtrack(i + 1, eval - curr, -curr);
                expr.resize(startLen);
                
                // Try * (undo prev, apply prev*curr)
                expr += "*" + currStr;
                backtrack(i + 1, eval - prev + prev * curr, prev * curr);
                expr.resize(startLen);
            }
        }
    };
    
    backtrack(0, 0, 0);
    return result;
}
```

---

## Visual Dry Run — "232", target=8

```
idx=0: try "2" (curr=2)
  eval=2, prev=2
  idx=1: try "3" (curr=3)
    +: eval=5, prev=3
      idx=2: try "2": +: 7≠8, -: 3≠8, *: 5-3+3*2=8 → wait
      Actually at idx=2, eval=5, try "2":
        +: 5+2=7≠8
        -: 5-2=3≠8
        *: 5-3+3*2=8=target ✓ → "2+3*2"
    *: eval=2-2+2*3=6, prev=6
      idx=2: try "2":
        +: 6+2=8=target ✓ → "2*3+2"
        -: 6-2=4≠8
        *: 6-6+6*2=12≠8
```

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Backtracking | O(4^N × N) | O(N) recursion + O(N) expression |

At each position between digits, 4 choices: join digits, +, -, *. String copying adds factor N.

---

## Similar Problems
- [Basic Calculator (LC #224)](https://leetcode.com/problems/basic-calculator/)
- [Target Sum (LC #494)](https://leetcode.com/problems/target-sum/)

## Related Patterns
- [Backtracking Subsets/Perms](../../Patterns/33_Backtracking_Subsets_Perms.md)
- [Expression Parsing Stack](../../Patterns/13_Expression_Parsing_Stack.md)
