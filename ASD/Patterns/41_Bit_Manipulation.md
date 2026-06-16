# 41 — Bit Manipulation

> **Recognize me when:** a problem involves **flags/sets in an integer**, "do it in O(1) space / without extra memory," counting/finding numbers by their bits, XOR tricks ("the one number that appears once"), subset enumeration, or power-of-two checks. Bit ops are O(1) and often replace a hash set or boolean array.

---

## The Idea

An integer is a row of bits you can read and flip individually. Mastering a handful of identities solves a surprising range of problems with no extra space.

```mermaid
flowchart LR
    note["Each bit = a yes/no fact. An int = up to 32/64 of them.<br/>Bit ops let you query/toggle/combine these facts in O(1)."]
```

---

## Essential Operations

```cpp
x & 1                // is x odd? (lowest bit)
x >> k, x << k       // divide / multiply by 2^k
(x >> i) & 1         // read bit i
x |  (1 << i)        // set   bit i to 1
x & ~(1 << i)        // clear bit i to 0
x ^  (1 << i)        // toggle bit i
x & (x - 1)          // clear the LOWEST set bit
x & (-x)             // isolate the LOWEST set bit
__builtin_popcount(x)// count set bits
```

> **`x & (x - 1)` is the workhorse:** subtracting 1 flips the lowest set bit and all zeros below it; ANDing removes exactly that lowest set bit. Looping `x &= x - 1` counts set bits in *as many iterations as there are 1s* (Brian Kernighan).

---

## Pattern A — XOR Tricks

XOR identities: `a ^ a = 0`, `a ^ 0 = a`, commutative/associative. XOR-ing all elements cancels pairs, leaving the loner.

```cpp
// Single Number — every element appears twice except one (LC #136)
int singleNumber(vector<int>& nums) {
    int x = 0;
    for (int v : nums) x ^= v;     // pairs cancel → leftover is the answer
    return x;
}

// Missing Number 0..n (LC #268): XOR indices and values
int missingNumber(vector<int>& nums) {
    int x = nums.size();
    for (int i = 0; i < (int)nums.size(); i++) x ^= i ^ nums[i];
    return x;
}
```

```mermaid
flowchart LR
    note["XOR all duplicates cancel to 0.<br/>Single Number II (triples) needs bit-counting mod 3 instead of plain XOR."]
```

> **Single Number II (every element thrice, one once):** plain XOR fails. Count each bit position mod 3 — bits belonging to the unique number leave a remainder of 1.

---

## Pattern B — Counting Bits / DP on Bits

```cpp
// Counting Bits 0..n (LC #338): dp[i] = dp[i >> 1] + (i & 1)
vector<int> countBits(int n) {
    vector<int> dp(n + 1, 0);
    for (int i = 1; i <= n; i++)
        dp[i] = dp[i >> 1] + (i & 1);   // i has same bits as i/2, plus its last bit
    return dp;
}
```

---

## Pattern C — Subset Enumeration via Bitmask

Each bit = "is element i in the subset?". Iterate all 2ⁿ subsets, or enumerate **submasks** of a mask.

```cpp
// All subsets of {0..n-1}
for (int mask = 0; mask < (1 << n); mask++)
    for (int i = 0; i < n; i++)
        if (mask & (1 << i)) { /* element i is in this subset */ }

// Iterate all submasks of `mask` (used in bitmask DP)
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) { /* sub ⊆ mask */ }
```

> **Submask trick `(sub - 1) & mask`:** decrement to "borrow" through the mask's set bits, then re-mask to stay a subset. This enumerates all submasks in O(3ⁿ) total across all masks — the heart of bitmask DP (see [Bitmask DP](52_DP_Bitmask.md)).

---

## Handy Identities & Checks

```cpp
bool isPowerOfTwo(int x){ return x > 0 && (x & (x - 1)) == 0; } // exactly one set bit
int  lowestSetBit(int x){ return x & (-x); }
int  turnOffLowest(int x){ return x & (x - 1); }
// swap without temp:  a ^= b; b ^= a; a ^= b;
```

> **Beware sign/overflow:** in C++ use `unsigned`/`long long` when shifting near the top bit; `1 << 31` overflows `int`. Prefer `1u << k` or `1LL << k` for high bits.

---

## Recognition Signals

- "Without extra space" / "O(1) memory" for set membership or counting.
- "Number that appears once/twice/thrice" → XOR or bit-count mod k.
- "Power of two," "count set bits," "single/missing/duplicate number."
- "Enumerate all subsets" or assignment over ≤ ~20 items → bitmask.
- Flags, permissions, state compression.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Single Number (LC #136) | Easy | XOR cancellation |
| Number of 1 Bits (LC #191) | Easy | popcount / Kernighan |
| Counting Bits (LC #338) | Easy | Bit DP |
| Missing Number (LC #268) | Easy | XOR / sum |
| Single Number II (LC #137) | Medium | Bit-count mod 3 |
| Sum of Two Integers (LC #371) | Medium | Add via XOR + carry |
| Subsets via bitmask (LC #78) | Medium | Enumerate masks |

---

## Related Files
- Patterns: [XOR Trie](32_XOR_Trie.md), [Bitmask DP](52_DP_Bitmask.md), [Math & Number Theory](42_Math_Number_Theory.md)
- Concepts: [Arrays and Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Bit Manipulation](../Problems/Bit_Manipulation/README.md)
