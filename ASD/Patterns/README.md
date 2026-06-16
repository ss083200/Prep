# Patterns — Algorithmic Problem-Solving Patterns

> 55 patterns that cover every type of DSA problem you'll encounter.  
> Each pattern file teaches: recognition signals, template code, canonical walkthrough, and curated problem list.

---

## Table of Contents

### Array & String Patterns (8)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 01 | [Two Pointers](01_Two_Pointers.md) | Two indices moving towards each other or same direction | Sorted arrays, pair finding, partitioning |
| 02 | [Sliding Window](02_Sliding_Window.md) | Fixed/variable window moving over array | Subarray/substring with constraints |
| 03 | [Binary Search](03_Binary_Search.md) | Halving search space | Sorted data, search on answer |
| 04 | [Prefix Sum & Difference Array](04_Prefix_Sum_Difference_Array.md) | Precompute cumulative sums | Range queries, subarray sums |
| 05 | [Cyclic Sort](05_Cyclic_Sort.md) | Place each number at its correct index | Arrays with values in [1,N] range |
| 06 | [Dutch National Flag](06_Dutch_National_Flag.md) | 3-way partition in single pass | Sort 0/1/2, partition around pivot |
| 07 | [Kadane's / Subarray](07_Kadanes_Subarray.md) | Track max ending here | Max subarray sum, max product |
| 08 | [Boyer-Moore Voting](08_Boyer_Moore_Voting.md) | Cancel different elements | Majority element (>n/2, >n/3) |

### Linked List Patterns (2)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 09 | [Fast & Slow Pointers](09_Fast_Slow_Pointers.md) | Two pointers at different speeds | Cycle detection, middle of list |
| 10 | [In-Place LL Reversal](10_In_Place_LL_Reversal.md) | Reverse links without extra space | Reverse full/partial, K-group reversal |

### Stack & Queue Patterns (3)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 11 | [Monotonic Stack](11_Monotonic_Stack.md) | Stack maintaining increasing/decreasing order | Next greater/smaller, histogram |
| 12 | [Monotonic Queue / Deque](12_Monotonic_Queue_Deque.md) | Deque maintaining order over window | Sliding window max/min |
| 13 | [Expression Parsing (Stack)](13_Expression_Parsing_Stack.md) | Stack-based evaluation | Brackets, calculators, decode string |

### Tree Patterns (5)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 14 | [Tree BFS](14_Tree_BFS.md) | Level-by-level processing | Level order, zigzag, right view |
| 15 | [Tree DFS](15_Tree_DFS.md) | Recursive/iterative depth exploration | Paths, diameter, max path sum |
| 16 | [Tree Views & Traversals](16_Tree_Views_Traversals.md) | Specialized view/order problems | Top/bottom/left/right view, boundary, vertical |
| 17 | [Tree Construction & LCA](17_Tree_Construction_LCA.md) | Build/reconstruct + ancestor queries | From traversals, serialize, LCA, kth ancestor |
| 18 | [Tree DP](18_Tree_DP.md) | DP with tree structure | Subtree problems, rerooting |

### Graph Patterns (9)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 19 | [Graph BFS/DFS](19_Graph_BFS_DFS.md) | Traverse all reachable nodes | Components, flood fill, islands |
| 20 | [Topological Sort](20_Topological_Sort.md) | Linear ordering of DAG | Course schedule, build order |
| 21 | [Union Find / DSU](21_Union_Find_DSU.md) | Dynamic connectivity queries | Components, cycle detection, MST |
| 22 | [Minimum Spanning Tree](22_Minimum_Spanning_Tree.md) | Min-cost tree connecting all nodes | Kruskal (DSU), Prim (heap) |
| 23 | [Shortest Path](23_Shortest_Path.md) | Min-cost path between nodes | Dijkstra, Bellman-Ford, Floyd-Warshall |
| 24 | [Bipartite & Coloring](24_Bipartite_Coloring.md) | 2-colorable graph check | Odd cycle detection, partition |
| 25 | [SCC (Tarjan/Kosaraju)](25_SCC_Tarjan_Kosaraju.md) | Find strongly connected components | Directed graph decomposition |
| 26 | [Bridges & Articulation Points](26_Bridges_Articulation_Points.md) | Critical edges/nodes | Network reliability |
| 27 | [Graph DP](27_Graph_DP.md) | DP on DAGs | Counting paths, longest path in DAG |

### Heap Patterns (3)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 28 | [Top K Elements](28_Top_K_Elements.md) | Maintain heap of size K | Kth largest, top K frequent |
| 29 | [Two Heaps](29_Two_Heaps.md) | Max-heap + min-heap together | Median of stream |
| 30 | [K-Way Merge](30_K_Way_Merge.md) | Merge K sorted sequences | Merge K lists, smallest range |

### Trie Patterns (2)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 31 | [Trie Operations](31_Trie_Operations.md) | Prefix tree for strings | Word search, autocomplete, prefix matching |
| 32 | [XOR Trie](32_XOR_Trie.md) | Bit-level trie for XOR queries | Maximum XOR, XOR pairs |

### Backtracking (2)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 33 | [Subsets & Permutations](33_Backtracking_Subsets_Perms.md) | Explore all combinations/arrangements | Generate subsets, permutations, combinations |
| 34 | [Grid & Board](34_Backtracking_Grid_Board.md) | Constraint satisfaction on grid | N-Queens, Sudoku, word search |

### Greedy (2)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 35 | [Interval Scheduling](35_Greedy_Interval_Scheduling.md) | Sort + greedy selection | Activity selection, meeting rooms, merge intervals |
| 36 | [General Greedy](36_Greedy_General.md) | Local optimal → global optimal | Jump game, gas station, candy |

### String Algorithms (4)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 37 | [KMP](37_KMP.md) | Failure function for pattern matching | O(n+m) substring search |
| 38 | [Z-Algorithm](38_Z_Algorithm.md) | Z-array for pattern occurrence | Pattern matching, periods |
| 39 | [Rabin-Karp](39_Rabin_Karp.md) | Rolling hash | Multiple pattern search, repeated DNA |
| 40 | [Manacher's (Palindromes)](40_Manacher_Palindromes.md) | Expand around center efficiently | All palindromic substrings in O(n) |

### Math & Bit Manipulation (3)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 41 | [Bit Manipulation](41_Bit_Manipulation.md) | XOR, AND, OR, shift tricks | Single number, subsets, counting bits |
| 42 | [Math & Number Theory](42_Math_Number_Theory.md) | Sieve, GCD, modular arithmetic | Primes, combinatorics, fast exponentiation |
| 43 | [Divide and Conquer](43_Divide_and_Conquer.md) | Split → solve → merge | Merge sort, quickselect, inversions |

### Dynamic Programming (12)
| # | Pattern | Core Idea | When to Use |
|---|---|---|---|
| 44 | [DP: Fibonacci / Linear](44_DP_Fibonacci_Linear.md) | `dp[i]` depends on previous 1-2 states | Climbing stairs, house robber, decode ways |
| 45 | [DP: 0/1 Knapsack](45_DP_01_Knapsack.md) | Include/exclude each item once | Subset sum, partition, target sum |
| 46 | [DP: Unbounded Knapsack](46_DP_Unbounded_Knapsack.md) | Unlimited use of each item | Coin change, rod cutting, perfect squares |
| 47 | [DP: LCS Variants](47_DP_LCS_Variants.md) | Compare two sequences | LCS, edit distance, SCS, interleaving |
| 48 | [DP: LIS](48_DP_LIS.md) | Longest increasing subsequence | LIS, bitonic, envelopes |
| 49 | [DP: Stock Problems](49_DP_Stock_Problems.md) | State machine for buy/sell | All stock variants (cooldown, fee, K tx) |
| 50 | [DP: Grid / Matrix](50_DP_Grid_Matrix.md) | 2D traversal with constraints | Unique paths, min cost path, cherry pickup |
| 51 | [DP: Interval](51_DP_Interval.md) | Partition range optimally | Matrix chain, burst balloons, palindrome partition |
| 52 | [DP: Bitmask](52_DP_Bitmask.md) | Track subset state in bitmask | TSP, assignment, all-nodes visit |
| 53 | [DP: Digit DP](53_DP_Digit_DP.md) | Count numbers with digit constraints | Numbers ≤ N with property X |
| 54 | [DP: String Matching](54_DP_String_Matching.md) | Pattern matching with DP | Wildcard, regex, word break |
| 55 | [DP: Trees](18_Tree_DP.md) | DP on tree structure | Subtree optimization, rerooting |

---

## Pattern Recognition Cheat Sheet

| Problem Signal | Try This Pattern |
|---|---|
| "Sorted array" + "find pair/triplet" | Two Pointers |
| "Subarray/substring" + "constraint" | Sliding Window |
| "Minimum/maximum" + "sorted or monotonic" | Binary Search |
| "Range query" or "prefix sum" | Prefix Sum |
| "Numbers 1 to N" + "missing/duplicate" | Cyclic Sort |
| "Next greater/smaller element" | Monotonic Stack |
| "Level by level" or "shortest path unweighted" | BFS |
| "All paths" or "backtrack" | DFS |
| "Group elements" or "connected" | Union Find / DSU |
| "K largest/smallest" or "stream" | Heap / Top K |
| "Prefix matching" or "word dictionary" | Trie |
| "Optimal substructure + overlapping subproblems" | DP |
| "Make locally best choice" | Greedy |
| "Generate all" or "constraint satisfaction" | Backtracking |
