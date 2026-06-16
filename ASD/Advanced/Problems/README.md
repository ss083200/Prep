# Advanced Problems

> Practice problems applying advanced data structures and algorithms. Each file contains a complete problem statement, detailed approach, ASCII visualization, full C++ solution, and complexity analysis.

---

## Problems by Topic

### Segment Tree & Lazy Propagation
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 1 | [Range Add Range Sum](01_Range_Add_Range_Sum.md) | Medium | Lazy propagation with additive updates |
| 2 | [Range Set Range Min](02_Range_Set_Range_Min.md) | Medium-Hard | Lazy with override semantics |
| 3 | [Distinct Values Queries](03_Distinct_Values_Queries.md) | Hard | Offline + BIT/Seg Tree |

### Sqrt Decomposition & Mo's Algorithm
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 4 | [Range Distinct Count](04_Range_Distinct_Count.md) | Medium-Hard | Mo's algorithm with frequency array |
| 5 | [Powerful Array](05_Powerful_Array.md) | Hard | Mo's with contribution tracking |

### Tree Decomposition (HLD / Centroid / Euler Tour)
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 6 | [Path Queries on Tree](06_Path_Queries_Tree.md) | Hard | HLD + Segment Tree |
| 7 | [Distance Queries in Tree](07_Distance_Queries_Tree.md) | Hard | Centroid decomposition |
| 8 | [Subtree Updates and Queries](08_Subtree_Updates_Queries.md) | Medium-Hard | Euler tour + BIT |

### String Algorithms (Suffix Array / Suffix Automaton / Aho-Corasick)
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 9 | [Longest Common Substring](09_Longest_Common_Substring.md) | Hard | Suffix Array + LCP |
| 10 | [Count Distinct Substrings](10_Count_Distinct_Substrings.md) | Medium-Hard | Suffix Automaton |
| 11 | [Multi-Pattern Search](11_Multi_Pattern_Search.md) | Hard | Aho-Corasick automaton |

### Network Flow & Matching
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 12 | [Maximum Bipartite Matching](12_Max_Bipartite_Matching.md) | Medium-Hard | Hopcroft-Karp |
| 13 | [Min Cut in Network](13_Min_Cut_Network.md) | Hard | Dinic's max flow |
| 14 | [Assignment Problem](14_Assignment_Problem.md) | Hard | Hungarian algorithm |

### 2-SAT & Logic
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 15 | [Satisfiability with Implications](15_2SAT_Satisfiability.md) | Hard | 2-SAT via SCC |

### Treap & Persistent Structures
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 16 | [Reverse Subarray](16_Reverse_Subarray.md) | Hard | Implicit Treap |
| 17 | [Kth Smallest in Range](17_Kth_Smallest_Range.md) | Hard | Persistent Segment Tree |

### FFT / NTT & Convolution
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 18 | [Polynomial Multiplication](18_Polynomial_Multiplication.md) | Medium | NTT template |
| 19 | [Count Sum Pairs](19_Count_Sum_Pairs.md) | Medium-Hard | FFT convolution |

### DP Optimization (CHT / D&C DP / Knuth)
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 20 | [Building Bridges](20_Building_Bridges.md) | Hard | Convex Hull Trick |
| 21 | [Partition Into K Segments](21_Partition_K_Segments.md) | Hard | D&C DP optimization |
| 22 | [Optimal BST Cost](22_Optimal_BST_Cost.md) | Hard | Knuth optimization |

### Game Theory
| # | Problem | Difficulty | Key Technique |
|---|---------|-----------|---------------|
| 23 | [Stone Game (Nim Variants)](23_Stone_Game_Nim.md) | Medium | Sprague-Grundy + XOR |
| 24 | [Game on Graph](24_Game_On_Graph.md) | Hard | Grundy on DAG |
| 25 | [Composite Game](25_Composite_Game.md) | Hard | Multi-pile Grundy XOR |

---

## How to Use These Problems
1. Read the problem statement completely
2. Think about which advanced technique applies (check the tag)
3. Try to code a solution before reading the approach
4. Compare with the detailed solution and walkthrough
5. Pay attention to edge cases and complexity analysis

## Difficulty Guide
- **Medium**: Straightforward application of the technique
- **Medium-Hard**: Requires combining the technique with a key insight
- **Hard**: Non-obvious reduction, multiple techniques, or tricky implementation
