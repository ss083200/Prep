# Concepts — Data Structures & Theory

> Deep understanding of how each data structure works internally.  
> Each file covers: internals, C++ implementation from scratch, complexity analysis, pitfalls, when to use.

---

## Table of Contents

| # | Topic | Key Coverage |
|---|---|---|
| 1 | [Arrays and Strings](Arrays_and_Strings.md) | STL vectors, multi-dim arrays, custom comparators, `sort()`, `lower_bound`, `next_permutation` |
| 2 | [Sorting Algorithms](Sorting_Algorithms.md) | Bubble, Selection, Insertion, Merge, Quick, Heap, Counting, Radix + custom comparators |
| 3 | [Linked Lists](Linked_Lists.md) | Singly/Doubly/Circular, LRU Cache (HashMap+DLL), LFU Cache, Clone with random pointer |
| 4 | [Stacks and Queues](Stacks_and_Queues.md) | Array/LL/two-queue impl, Deque, Circular Queue, Monotonic variants |
| 5 | [Trees, Binary Trees & BST](Trees_Binary_Trees_BST.md) | All traversals (recursive+iterative+Morris), BST ops, AVL/Red-Black concepts |
| 6 | [Heaps & Priority Queue](Heaps_Priority_Queue.md) | Min/max heap from scratch, heapify, heap sort, STL `priority_queue` with custom comparators |
| 7 | [Hash Tables](Hash_Tables.md) | Hashing internals, chaining vs open addressing, rolling hash, STL internals |
| 8 | [Graphs](Graphs.md) | Adjacency matrix vs list vs edge list, representations in C++ |
| 9 | [Tries](Tries.md) | Trie node struct, insert/search/delete, compressed trie |
| 10 | [Union Find / DSU](Union_Find_DSU.md) | Union by rank, path compression, weighted DSU, bipartite DSU |
| 11 | [Segment Trees](Segment_Trees.md) | Build, query, point update, range update, lazy propagation |
| 12 | [Fenwick Tree / BIT](Fenwick_Tree_BIT.md) | 1D and 2D BIT, point update, range sum |
| 13 | [Dynamic Programming Concepts](Dynamic_Programming_Concepts.md) | Recursion→memo→tabulation, forward vs backward DP, space optimization, state definition |

---

## How to Read These Files

Each concept file follows this structure:
1. **What & Why** — What makes this DS unique, when to reach for it
2. **Internal Mechanics** — How it actually works in memory
3. **C++ Implementation** — From scratch, with explanation of design choices
4. **Operations & Complexity** — All operations with O() analysis and *why*
5. **STL Equivalents** — How to use C++ STL for this DS
6. **Common Pitfalls** — Edge cases that trip people up in interviews
7. **When to Use vs Alternatives** — Decision framework
8. **Resources** — Links to videos, articles for deeper understanding
