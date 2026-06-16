# Recursion → Memoization → Tabulation: The Complete Process

> **The golden rule:** Don't memorize code. Memorize the **process**. Every DP problem follows the same mechanical conversion.

---

## The 3-Step Journey

```mermaid
flowchart LR
    A["1. Recursion<br/>(Top-Down,<br/>try all choices)"] --> B["2. Memoization<br/>(Top-Down + Cache,<br/>avoid re-work)"]
    B --> C["3. Tabulation<br/>(Bottom-Up,<br/>fill table iteratively)"]
    C --> D["4. Space Optimize<br/>(optional)"]
```

| Step | Approach | Time | Space | When to Use |
|------|----------|------|-------|-------------|
| Recursion | Top-down, explore all | Exponential | O(depth) stack | Think through the problem |
| Memoization | Top-down + hashmap/array | O(states × choices) | O(states) + stack | Quick fix for TLE |
| Tabulation | Bottom-up iterative | O(states × choices) | O(states) | Production / interviews |
| Space Opt. | Bottom-up, fewer rows | Same time | O(row/prev) | When space matters |

---

## The Mechanical Process

### Step 1: Write Recursion

Ask yourself:
1. **What choice do I make at each step?** → This becomes your branching
2. **What changes with each choice?** → These are your **state variables** (function params)
3. **When do I stop?** → This is your **base case**

### Step 2: Add Memoization (Mechanical — just cache)

1. Create a cache indexed by your state variables
2. Before computing, check if state is in cache → return cached
3. After computing, store result in cache → return it

**That's it. No logic changes.**

### Step 3: Convert to Tabulation (The interesting part)

This requires understanding **dependency direction**. Here's the process:

```
╔════════════════════════════════════════════════════════════════════════╗
║  TABULATION CONVERSION — 4 QUESTIONS:                                 ║
║                                                                        ║
║  1. What are my state variables?                                      ║
║     → These become your table dimensions (dp[i], dp[i][j], etc.)     ║
║                                                                        ║
║  2. What is my base case?                                             ║
║     → Pre-fill these cells BEFORE the loop starts                    ║
║                                                                        ║
║  3. What does each state depend on?                                   ║
║     → This tells you the DIRECTION of your loops                     ║
║     → Fill from base case OUTWARD toward the answer                  ║
║                                                                        ║
║  4. Where is my final answer?                                         ║
║     → Return dp[that cell] (often dp[0] or dp[n])                   ║
║                                                                        ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Critical Mental Model: Base Cases in Tabulation

```
╔════════════════════════════════════════════════════════════════════════╗
║  Recursion:                                                           ║
║      Base case RETURNS a fixed answer.                                ║
║                                                                        ║
║  Tabulation:                                                          ║
║      Base case cells are PRE-FILLED.                                  ║
║      Never recompute them.                                            ║
║                                                                        ║
║  After writing tabulation, always ask:                                ║
║  "Does my loop ever touch a cell that I manually initialized?"       ║
║  If yes → Should it be recomputed? If no → SKIP it (continue).      ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Dependency Direction — The Key to Loop Direction

```mermaid
flowchart TD
    A["Look at your recurrence"] --> B{"dp[i] depends on..."}
    B -->|"dp[i-1], dp[i-2], ..."| C["Smaller indices<br/>→ Loop FORWARD<br/>i = 0 → n"]
    B -->|"dp[i+1], dp[i+2], ..."| D["Larger indices<br/>→ Loop BACKWARD<br/>i = n → 0"]
    B -->|"dp[i][j] depends on dp[i-1][j-1]"| E["Previous row, earlier col<br/>→ Forward both"]
    B -->|"dp[i][j] depends on dp[i+1][j+1]"| F["Next row, later col<br/>→ Backward both"]
```

**Simple rule:** By the time you compute `dp[i][j]`, every cell it depends on must **already be filled**.

---

## Why This Process Works Every Time

The recursion tells you the dependency graph. Memoization just avoids redundant computation. Tabulation fills the same states in a valid topological order of that dependency graph.

```
Recursion: f(5) calls f(4), f(3)
           f(4) calls f(3), f(2)
           f(3) calls f(2), f(1)

Dependency graph:
  f(5) → f(4) → f(3) → f(2) → f(1) → f(0)  [base]

Valid fill order: f(0), f(1), f(2), f(3), f(4), f(5)
                  → Loop forward: for i = 0 to 5
```

---

## Summary Checklist

Before moving on to examples, here's your interview checklist:

```
□ Can I identify the CHOICES at each step?
□ Can I identify the STATE (what changes)?
□ Can I write the BASE CASE?
□ For tabulation:
  □ What cells do I pre-fill?
  □ What direction do dependencies flow?
  □ Does my loop accidentally overwrite base cases?
  □ Where do I read my final answer from?
```

---

**Next:** See detailed examples in:
- [02_Examples_1D.md](02_Examples_1D.md) — Coin Change, House Robber, Decode Ways
- [03_Examples_2D.md](03_Examples_2D.md) — Coin Change II, Interleaving String, Target Sum
