# Lemonade Change — LC #860

**Pattern:** Greedy  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #860](https://leetcode.com/problems/lemonade-change/)

---

## Problem Statement

Lemonade costs $5. Customers pay with $5, $10, or $20. Can you provide correct change for everyone (process in order)?

---

## Optimal — Greedy — O(N)

```cpp
bool lemonadeChange(vector<int>& bills) {
    int five = 0, ten = 0;
    for (int bill : bills) {
        if (bill == 5) five++;
        else if (bill == 10) { five--; ten++; }
        else {  // $20: prefer giving $10+$5, else three $5s
            if (ten > 0) { ten--; five--; }
            else five -= 3;
        }
        if (five < 0) return false;
    }
    return true;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)
