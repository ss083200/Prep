# Mathematics for DSA & Competitive Programming

> Essential mathematical concepts that are frequently needed when solving DSA problems and in competitive programming.

---

## Topics

| # | Topic | File | Key Concepts |
|---|---|---|---|
| 1 | [Number Theory](./Number_Theory.md) | GCD, LCM, Euclidean Algorithm | Extended GCD, Euler's Totient, Diophantine Equations |
| 2 | [Modular Arithmetic](./Modular_Arithmetic.md) | Mod Operations, Inverse, CRT | Fast Power, Fermat's Theorem, Chinese Remainder Theorem |
| 3 | [Prime Numbers & Sieve](./Prime_Numbers_Sieve.md) | Primes, Factorization, Divisors | Sieve of Eratosthenes, Linear Sieve, Miller-Rabin, Pollard's Rho |
| 4 | [Combinatorics](./Combinatorics.md) | Counting, nCr, nPr | Catalan, Stars & Bars, Inclusion-Exclusion, Derangements |
| 5 | [Permutations & Combinations](./Permutations_Combinations.md) | All P&C Types, Restrictions | Circular, Derangements, Distribution, Code Templates |
| 6 | [Binary Exponentiation](./Binary_Exponentiation.md) | Fast Power, Matrix Exponentiation | Linear Recurrences in O(log n), Permutation Power |
| 7 | [Probability & Expected Value](./Probability_Expected_Value.md) | Linearity of Expectation, Geometric Distribution | Coupon Collector, Probabilistic DP |
| 8 | [Computational Geometry](./Computational_Geometry.md) | Cross Product, Convex Hull | Segment Intersection, Pick's Theorem, Shoelace Formula |
| 9 | [Game Theory & Nim](./Game_Theory_Nim.md) | Nim, Sprague-Grundy Theorem | Grundy Values, Wythoff, Staircase Nim |
| 10 | [Graph Theory Math](./Graph_Theory_Math.md) | Euler/Hamiltonian, Coloring, Matching | König's, Hall's, Planarity, Flow Theorems |
| 11 | [Disjoint Set Union](./Disjoint_Set_Union.md) | Union-Find, Equivalence Classes | Weighted DSU, Rollback, Kruskal's, Small-to-Large |

---

## When You Need What

```
┌────────────────────────────────────────────────────────────────────┐
│ PROBLEM SAYS...               │ YOU NEED...                        │
├────────────────────────────────────────────────────────────────────┤
│ "Answer mod 10⁹+7"           │ Modular Arithmetic                 │
│ "Count the number of ways"   │ Combinatorics / P&C + Mod Arith    │
│ "Find GCD / LCM"            │ Number Theory                      │
│ "Is it prime?" / "factorize" │ Prime Numbers & Sieve              │
│ "Fibonacci / recurrence"     │ Matrix Exponentiation              │
│ "Expected value of..."       │ Probability & Expected Value       │
│ "Who wins the game?"        │ Game Theory (Grundy/Nim)            │
│ "Convex hull / area"        │ Computational Geometry              │
│ "n up to 10¹⁸"             │ Binary Exponentiation / Mat Exp     │
│ "Euler's totient / φ(n)"    │ Number Theory                      │
│ "nCr for large n"           │ Combinatorics (Lucas / precompute) │
│ "Intersection / distance"   │ Computational Geometry              │
│ "Are x and y connected?"    │ Disjoint Set Union                 │
│ "Euler path / circuit"      │ Graph Theory Math                   │
│ "Arrange / select items"    │ Permutations & Combinations         │
│ "Minimum spanning tree"     │ DSU + Kruskal's                    │
│ "Match pairs optimally"     │ Graph Theory (König / Hall's)      │
└────────────────────────────────────────────────────────────────────┘
```

---

## Prerequisite Order

```mermaid
flowchart TD
    NT[Number Theory<br/>GCD, LCM, Euler] --> MA[Modular Arithmetic<br/>mod, inverse, CRT]
    PS[Prime Numbers<br/>Sieve, Factorization] --> MA
    MA --> CB[Combinatorics<br/>nCr, Catalan, PIE]
    MA --> PC[Permutations & Combinations<br/>All P&C types]
    MA --> BE[Binary Exponentiation<br/>Fast Power, Matrix Exp]
    BE --> CB
    CB --> PE[Probability<br/>Expected Value]
    NT --> GT[Game Theory<br/>Nim, Grundy]
    NT --> CG[Computational Geometry<br/>Cross Product, Convex Hull]
    NT --> DSU[Disjoint Set Union<br/>Union-Find, Connectivity]
    DSU --> GM[Graph Theory Math<br/>Euler, Coloring, Matching]
    CB --> GM
```

Start with **Number Theory** and **Primes**, then move to **Modular Arithmetic** (builds on both), then **Combinatorics**, **P&C**, and **Binary Exponentiation** (use mod arithmetic heavily). **Probability**, **Geometry**, **Game Theory**, **Graph Theory**, and **DSU** can be studied independently after the core.
