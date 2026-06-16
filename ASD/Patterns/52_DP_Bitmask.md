# 52 — DP: Bitmask DP

> **Recognize me when:** you assign/visit a **small set (≤ ~20 elements)** where the state is "**which subset is already used/visited**" — Travelling Salesman, task↔worker assignment, "minimum cost to visit all nodes," counting permutations under constraints, partition into matched groups. The mask is an integer whose bits encode set membership.

---

## The Idea

Represent a subset of `n` items as an `n`-bit integer: bit `i` set ⇒ item `i` is included. `dp[mask]` (often with an extra index) holds the best answer for that exact subset. Transitions add one element (set one more bit).

```mermaid
flowchart LR
    note["mask = 0b1011 → items {0,1,3} chosen.<br/>dp[mask] answers 'best for exactly this subset'. 2ⁿ masks total → feasible only for small n."]
```

> **Why n ≤ ~20:** there are `2ⁿ` masks, and transitions add an O(n) (or O(2ⁿ) for submasks) factor. Beyond ~20–22 bits the state space explodes — bitmask DP is for *small-N, exponential-without-it* problems.

---

## Worked Example — Assignment Problem (LC #1879-style)

Assign `n` tasks to `n` workers minimizing total cost. `dp[mask]` = min cost having assigned the tasks in `mask`; the number of set bits tells you which worker you're assigning now.

```cpp
int minCost(vector<vector<int>>& cost) {        // cost[worker][task]
    int numTasks = cost.size();
    vector<int> dp(1 << numTasks, INT_MAX);
    dp[0] = 0;  // nothing assigned yet

    for (int mask = 0; mask < (1 << numTasks); mask++) {
        if (dp[mask] == INT_MAX) continue;

        // The number of bits set = how many tasks assigned = which worker is next
        int worker = __builtin_popcount(mask);
        if (worker == numTasks) continue;

        // Try assigning each unassigned task to this worker
        for (int task = 0; task < numTasks; task++) {
            if (mask & (1 << task)) continue;  // task already assigned

            int newMask = mask | (1 << task);
            dp[newMask] = min(dp[newMask], dp[mask] + cost[worker][task]);
        }
    }

    return dp[(1 << numTasks) - 1];  // all tasks assigned
}
```

```mermaid
flowchart TD
    A["dp[mask]"] --> B["worker = popcount(mask)"]
    B --> C["for each unset task bit"]
    C --> D["dp[mask | bit] = min(..., dp[mask] + cost[worker][task])"]
    note["popcount(mask) doubles as 'how many assigned so far' = the index of the next worker."]
```

> **`popcount(mask)` as a free index.** The number of set bits = how many items are already placed, which often *is* the next position/worker — so you avoid an extra dimension. This trick is everywhere in assignment-style bitmask DP.

---

## Worked Example — Travelling Salesman (TSP, Held–Karp)

`dp[mask][i]` = min cost of a path that visits exactly the cities in `mask` and **ends at city `i`**.

```cpp
int tsp(vector<vector<int>>& dist) {
    int numCities = dist.size();
    vector<vector<int>> dp(1 << numCities, vector<int>(numCities, INT_MAX));

    // Start at city 0, only city 0 visited (mask = 0b0001)
    dp[1][0] = 0;

    for (int mask = 1; mask < (1 << numCities); mask++) {
        for (int lastCity = 0; lastCity < numCities; lastCity++) {
            // Skip if this state is unreachable, or lastCity isn't in the mask
            if (dp[mask][lastCity] == INT_MAX) continue;
            if (!(mask & (1 << lastCity))) continue;

            // Try going to every unvisited city
            for (int nextCity = 0; nextCity < numCities; nextCity++) {
                if (mask & (1 << nextCity)) continue;  // already visited

                int newMask = mask | (1 << nextCity);
                dp[newMask][nextCity] = min(
                    dp[newMask][nextCity],
                    dp[mask][lastCity] + dist[lastCity][nextCity]
                );
            }
        }
    }

    // Find the best tour: visited all cities, then return to city 0
    int fullMask = (1 << numCities) - 1;
    int bestTour = INT_MAX;
    for (int lastCity = 1; lastCity < numCities; lastCity++) {
        if (dp[fullMask][lastCity] != INT_MAX) {
            bestTour = min(bestTour, dp[fullMask][lastCity] + dist[lastCity][0]);
        }
    }

    return bestTour;
}
```

> **TSP needs the "ending city" dimension.** Cost-to-extend depends on *where you currently are*, so `dp[mask][i]` carries the last city. This `O(2ⁿ · n²)` Held–Karp is the textbook exponential improvement over `O(n!)` brute force.

---

## Submask Enumeration (Partition-style DP)

Some problems split a mask into two parts (e.g. partition into valid groups). Enumerate all **submasks** of `mask` efficiently:

```cpp
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
    int other = mask ^ sub;                       // complementary submask
    // combine dp[sub] and dp[other]
}
```

Total cost across all masks is `O(3ⁿ)` (each element is in `sub`, in `other`, or out). Used in "partition array into K subsets," "minimum sessions," "campus bikes."

```mermaid
flowchart LR
    note["(sub - 1) & mask walks every subset of mask.<br/>Σ over masks of 2^popcount(mask) = 3ⁿ → submask DP is O(3ⁿ)."]
```

---

## Recognition Signals

- "Visit all nodes / cities" with `n ≤ ~20` → TSP / Hamiltonian.
- "Assign each X to a Y minimizing cost" (perfect matching).
- "Partition into groups / sessions" where membership matters.
- State = "which elements have been used so far."
- Constraints scream exponential but `n` is tiny.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Shortest Path Visiting All Nodes (LC #847) | Hard | BFS + bitmask |
| Minimum Cost to Connect Two Groups (LC #1595) | Hard | Assignment + submask |
| Partition to K Equal Sum Subsets (LC #698) | Medium | Mask + buckets |
| Maximum Students Taking Exam (LC #1349) | Hard | Row-by-row bitmask |
| Number of Ways to Wear Hats (LC #1434) | Hard | Bitmask over people |
| Campus Bikes II (LC #1066) | Medium | Assignment DP |
| Travelling Salesman (Held–Karp) | Hard | Classic TSP |

---

## Related Files
- Patterns: [Bit Manipulation](41_Bit_Manipulation.md), [0/1 Knapsack DP](45_DP_01_Knapsack.md), [Graph DP](27_Graph_DP.md), [Backtracking: Subsets/Perms](33_Backtracking_Subsets_Perms.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md), [Bit Manipulation](../Problems/Bit_Manipulation/README.md)
