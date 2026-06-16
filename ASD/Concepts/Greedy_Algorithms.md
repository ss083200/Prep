# Greedy Algorithms — Concept & Theory

> **Goal:** Understand the greedy paradigm — when it works, how to prove correctness, and the common patterns. Greedy makes the locally optimal choice at each step hoping to find the global optimum.

---

## 1. What is Greedy?

```
╔══════════════════════════════════════════════════════════════╗
║  GREEDY ALGORITHM:                                           ║
║                                                              ║
║  At each step, make the choice that looks BEST right now    ║
║  Never reconsider past choices (no backtracking)            ║
║  Hope: local optima → global optimum                        ║
║                                                              ║
║  KEY DIFFERENCE from DP:                                     ║
║  • Greedy: make ONE choice, move on (top-down, no table)   ║
║  • DP: consider ALL choices, pick best (bottom-up, table)  ║
╚══════════════════════════════════════════════════════════════╝
```

---

## 2. When Does Greedy Work?

A problem must have BOTH properties:

### Property 1: Greedy Choice Property
> Making the locally optimal choice leads to a globally optimal solution.
> i.e., there exists an optimal solution that includes our greedy choice.

### Property 2: Optimal Substructure
> After making the greedy choice, the remaining problem is a smaller instance of the same problem.

```
┌────────────────────────────────────────────────────┐
│  DOES MY PROBLEM HAVE GREEDY CHOICE PROPERTY?      │
│                                                     │
│  Test: "If I make the obvious best local choice,   │
│  can I prove no other choice leads to a better     │
│  overall solution?"                                 │
│                                                     │
│  If YES → Greedy works                             │
│  If NO  → Need DP or other approach               │
│                                                     │
│  Common proof technique: EXCHANGE ARGUMENT          │
│  "Assume optimal doesn't use our greedy choice.   │
│   Show we can swap in our choice without making   │
│   the solution worse."                             │
└────────────────────────────────────────────────────┘
```

---

## 3. Greedy vs DP — Decision Guide

```
Coin change with {1, 5, 10, 25}:
  Make change for 36¢
  Greedy: 25 + 10 + 1 = 3 coins ✓ (works for US coins!)
  
Coin change with {1, 3, 4}:
  Make change for 6¢
  Greedy: 4 + 1 + 1 = 3 coins ✗
  Optimal: 3 + 3 = 2 coins
  → Greedy FAILS! Need DP.

The difference: US coin denominations have special structure
that makes greedy work. Arbitrary denominations don't.
```

---

## 4. Common Greedy Patterns

### Pattern 1: Sorting + Greedy Selection

Most greedy problems start with **sorting** by some criterion, then selecting greedily.

```
Activity Selection:
  Input: activities with [start, end] times
  Goal: select maximum non-overlapping activities
  
  Greedy: Sort by END TIME, pick earliest-ending first
  
  Activities: [1,4] [3,5] [0,6] [5,7] [3,9] [5,9] [6,10] [8,11] [8,12] [2,14]
  Sorted by end: [1,4] [3,5] [0,6] [5,7] [3,9] [5,9] [6,10] [8,11] [8,12] [2,14]
  
  Pick [1,4] → next must start ≥ 4
  Pick [5,7] → next must start ≥ 7
  Pick [8,11] → next must start ≥ 11
  Answer: 3 activities (this IS optimal!)
```

```cpp
int activitySelection(vector<pair<int,int>>& activities) {
    sort(activities.begin(), activities.end(), 
         [](auto& a, auto& b) { return a.second < b.second; });
    
    int count = 1, lastEnd = activities[0].second;
    for (int i = 1; i < activities.size(); i++) {
        if (activities[i].first >= lastEnd) {
            count++;
            lastEnd = activities[i].second;
        }
    }
    return count;
}
```

### Pattern 2: Priority Queue Greedy

```
Huffman Coding:
  Always merge the two SMALLEST frequency nodes first.
  Use a min-heap to efficiently get the smallest.

  Frequencies: a=5, b=9, c=12, d=13, e=16, f=45
  
  Merge 5+9=14, Merge 12+13=25, Merge 14+16=30, 
  Merge 25+30=55, Merge 45+55=100
  
  This gives the optimal prefix-free encoding.
```

### Pattern 3: Greedy Scheduling

```
Job Sequencing with Deadlines:
  Jobs: {profit, deadline}
  Schedule at most one job per time slot
  Greedy: Sort by profit (descending), assign to latest available slot

  Jobs: {100,2} {19,1} {27,2} {25,1} {15,3}
  Sort by profit: {100,2} {27,2} {25,1} {19,1} {15,3}
  
  Slot 2: Job(100,2) ✓
  Slot 1: Job(27,2) → slot 2 taken, try slot 1 ✓
  Slot 1: Job(25,1) → slot 1 taken ✗
  Slot 1: Job(19,1) → slot 1 taken ✗
  Slot 3: Job(15,3) ✓
  
  Total profit: 100 + 27 + 15 = 142
```

### Pattern 4: Interval/Range Greedy

```
Minimum Platforms (Train Station):
  Arrivals:  [9:00, 9:40, 9:50, 11:00, 15:00, 18:00]
  Departures:[9:10, 12:00, 11:20, 11:30, 19:00, 20:00]
  
  Sort all events by time:
  9:00(+) 9:10(-) 9:40(+) 9:50(+) 11:00(+) 11:20(-) 11:30(-) 12:00(-) ...
  
  Track current platforms needed: max concurrent = answer
  +1 at arrival, -1 at departure → sweep line approach
```

---

## 5. Proving Greedy Correctness — Exchange Argument

```
EXCHANGE ARGUMENT TEMPLATE:
═══════════════════════════

1. Let G = greedy solution, O = any optimal solution
2. If G = O, done.
3. If G ≠ O, find first place where they differ.
4. Show: swapping O's choice with G's choice doesn't make O worse.
5. Repeat until O = G → G is also optimal.

Example proof for Activity Selection:
  Greedy picks activity with earliest END time.
  Suppose optimal O picks activity a (ends later) instead of greedy's b (ends earlier).
  Swap a for b in O: since b ends earlier, anything compatible with a 
  is also compatible with b → O with swap is still valid and same size.
  → Greedy's choice is at least as good. ∎
```

---

## 6. Classic Greedy Problems

| Problem | Greedy Strategy | Sort By |
|---------|----------------|---------|
| Activity Selection | Pick earliest ending | End time ↑ |
| Fractional Knapsack | Pick highest value/weight | Ratio ↓ |
| Huffman Encoding | Merge two smallest | Frequency (heap) |
| Job Sequencing | Pick most profitable | Profit ↓ |
| Minimum Platforms | Sweep line | Event time ↑ |
| Jump Game | Farthest reachable | Left to right |
| Assign Cookies | Smallest cookie for smallest child | Size ↑ |
| Gas Station | Track surplus | Circular scan |
| Candy Distribution | Two-pass (left, right) | — |

---

## 7. When Greedy FAILS

```
Problems where greedy looks tempting but DOESN'T work:

1. 0/1 Knapsack: can't take fractions → need DP
2. Longest Path in graph: greedy gives wrong answer → NP-hard in general
3. Coin Change (arbitrary coins): greedy may use more coins → DP
4. Traveling Salesman: nearest neighbor heuristic ≠ optimal → NP-hard
5. Matrix Chain Multiplication: can't greedily pick split → interval DP

RED FLAG: If problem says "minimize cost" or "maximize value"
AND choices are interdependent → likely need DP.
```

---

## 8. Greedy Implementation Template

```cpp
// Generic greedy pattern
int greedySolve(vector<Item>& items) {
    // Step 1: Sort by greedy criterion
    sort(items.begin(), items.end(), comparator);
    
    int result = 0;
    State state = initialState;
    
    // Step 2: Greedily select items
    for (auto& item : items) {
        if (isCompatible(item, state)) {
            result += item.value;
            state = update(state, item);
        }
    }
    
    return result;
}
```

---

## 9. Complexity

Greedy algorithms are typically very efficient:
- **Sorting step:** O(N log N)
- **Selection step:** O(N) single pass
- **With priority queue:** O(N log N)
- **Total:** Usually O(N log N)

This is much better than DP which often requires O(N²) or more.

---

## 10. Key Takeaways

- Greedy = make the locally best choice, never look back
- Works ONLY when greedy choice property + optimal substructure hold
- Most greedy problems involve **sorting** by the right criterion
- Prove correctness with **exchange argument** (swap greedy ↔ other, show no worse)
- If greedy doesn't work → usually need DP
- Common mistake: assuming greedy works without proof → always verify with counterexamples
- Interview tip: if you choose greedy, be ready to justify WHY it's correct
