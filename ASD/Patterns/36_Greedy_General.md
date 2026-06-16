# 36 — Greedy (General Strategies)

> **Recognize me when:** a problem asks for an **optimum** (max/min) and a **locally best choice** at each step provably leads to the global best — no need to explore all options like DP. Greedy is fast (often O(N) or O(N log N)) but you must **justify** that the greedy choice is safe.

---

## The Idea

At every step, commit to the choice that looks best **right now** and never reconsider. This works only when the problem has the **greedy-choice property** (a local optimum extends to a global one) and **optimal substructure**.

```mermaid
flowchart TD
    Step["at each step"] --> Pick["take the locally optimal choice"]
    Pick --> Commit["commit, never backtrack"]
    Commit --> More{"more steps?"}
    More -->|yes| Step
    More -->|no| Done["global optimum (if greedy-choice holds)"]
```

> **Greedy vs DP — the dividing line:** if a locally optimal choice can be proven safe (exchange argument), greedy wins on speed. If choices interact and a locally bad choice can pay off later, you need DP. When unsure, *prove* greedy with a counterexample hunt before trusting it.

---

## Pattern A — Jump Game (Reachability Greedy, LC #55 / #45)

Track the **farthest reachable index**; you succeed if it ever reaches the end.

```cpp
bool canJump(vector<int>& nums) {
    int reach = 0;
    for (int i = 0; i < (int)nums.size(); i++) {
        if (i > reach) return false;            // stuck before this index
        reach = max(reach, i + nums[i]);        // greedily extend reach
    }
    return true;
}
```

**Jump Game II (min jumps)** — BFS-like greedy: extend the current jump's window, increment jumps when you exhaust it.

```cpp
int jump(vector<int>& nums) {
    int jumps = 0, curEnd = 0, farthest = 0;
    for (int i = 0; i + 1 < (int)nums.size(); i++) {
        farthest = max(farthest, i + nums[i]);
        if (i == curEnd) { jumps++; curEnd = farthest; }  // must jump now
    }
    return jumps;
}
```

---

## Pattern B — Gas Station (LC #134)

If total gas ≥ total cost, a solution exists. Greedily reset the start whenever the running tank goes negative.

```cpp
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < (int)gas.size(); i++) {
        int diff = gas[i] - cost[i];
        total += diff;
        tank  += diff;
        if (tank < 0) { start = i + 1; tank = 0; }   // can't reach i+1 from current start
    }
    return total >= 0 ? start : -1;
}
```

```mermaid
flowchart LR
    note["If you run dry at station i, no start in [start..i] works →<br/>jump start to i+1. One pass, O(N)."]
```

---

## Pattern C — Greedy with Sorting (Assign / Pair)

Sort, then greedily match. **Assign Cookies (LC #455):** sort children and cookies, give the smallest sufficient cookie to the least greedy child.

```cpp
int findContentChildren(vector<int>& g, vector<int>& s) {
    sort(g.begin(), g.end()); sort(s.begin(), s.end());
    int i = 0, j = 0;
    while (i < (int)g.size() && j < (int)s.size()) {
        if (s[j] >= g[i]) i++;       // cookie satisfies this child
        j++;                          // move to next cookie either way
    }
    return i;                         // satisfied children
}
```

---

## Pattern D — Greedy with a Heap (Repeated Best Choice)

When the "best local choice" changes dynamically, a heap surfaces it in O(log N). Examples: **Task Scheduler (LC #621)** (always run the most frequent eligible task), **Reorganize String (LC #767)**, **Minimum Cost to Connect Sticks (LC #1167)**.

```mermaid
flowchart LR
    note["Heap = 'current best option' oracle.<br/>Pop best, apply, push updated state — repeat."]
```

---

## How to Trust a Greedy

1. **Exchange argument:** show any optimal solution can be transformed to start with the greedy choice without getting worse.
2. **Stay-ahead:** prove greedy is always ≥ any other strategy at each step.
3. **Counterexample hunt:** if you can't break it with small cases, and a proof sketch holds, proceed.

---

## Recognition Signals

- "Maximum / minimum number of …" with an obvious "best next step."
- "Can you reach / cover / complete …" reachability problems.
- "Assign / pair / match" after sorting.
- "Always pick the largest/smallest/most-frequent remaining" → heap greedy.
- Problem feels like DP but a safe local choice exists (verify!).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Assign Cookies (LC #455) | Easy | Sort + two pointers |
| Jump Game (LC #55) | Medium | Reachability greedy |
| Jump Game II (LC #45) | Medium | Min jumps window |
| Gas Station (LC #134) | Medium | Running-tank reset |
| Task Scheduler (LC #621) | Medium | Heap / math greedy |
| Partition Labels (LC #763) | Medium | Last-occurrence greedy |
| Candy (LC #135) | Hard | Two-pass greedy |

---

## Related Files
- Patterns: [Greedy: Interval Scheduling](35_Greedy_Interval_Scheduling.md), [Top-K Elements](28_Top_K_Elements.md), [Two Pointers](01_Two_Pointers.md)
- Concepts: [Sorting Algorithms](../Concepts/Sorting_Algorithms.md), [Heaps / Priority Queue](../Concepts/Heaps_Priority_Queue.md), [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Greedy](../Problems/Greedy/README.md)
