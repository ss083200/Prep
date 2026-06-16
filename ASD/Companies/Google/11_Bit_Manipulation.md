# Google — Bit Manipulation (8 Problems)

---

## Core Bit Operations Cheat Sheet

```cpp
// Essential tricks Google expects you to know:
x & (x-1)       // Clear lowest set bit (also: check if power of 2 → == 0)
x & (-x)        // Isolate lowest set bit (= x & (~x+1))
x ^ x == 0      // XOR self = 0
x ^ 0 == x      // XOR with 0 = x
__builtin_popcount(x)   // Count set bits (GCC)
__builtin_clz(x)        // Count leading zeros
x >> k          // Right shift (divide by 2^k)
x << k          // Left shift  (multiply by 2^k)
(x >> k) & 1    // Check if bit k is set
x | (1 << k)    // Set bit k
x & ~(1 << k)   // Clear bit k
x ^ (1 << k)    // Toggle bit k
```

```
╔══════════════════════════════════════════════════════════════════╗
║  TWO MOST IMPORTANT XOR PROPERTIES:                             ║
║                                                                  ║
║  1. x ^ x = 0   (same values cancel out)                       ║
║  2. x ^ 0 = x   (XOR with 0 = identity)                       ║
║                                                                  ║
║  Consequence: XOR all elements in [1..n] with actual array     ║
║  → All duplicates cancel → leaves the missing number           ║
║                                                                  ║
║  Also: XOR is commutative & associative → order doesn't matter ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Problem 1: Single Number (LC #136) ⭐⭐⭐⭐⭐

**Frequency:** Most common bit manipulation warm-up at Google

### Problem
Every element appears twice except one. Find that element in O(N) time and O(1) space.

**Example:**
```
Input:  [4, 1, 2, 1, 2]
Output: 4
```

### Why HashMap is wrong here
> "HashMap is O(N) time and O(N) space. Interviewer will immediately ask: can you do O(1) space? THAT is the actual question."

### Intuition
> "XOR all numbers together. Pairs cancel (a ^ a = 0). The lone number remains."

```cpp
int singleNumber(vector<int>& nums) {
    int result = 0;
    for (int num : nums) result ^= num;
    return result;
}
```

| Time: O(N) | Space: O(1) |

**Follow-up:** Single Number II (LC #137) — every element appears 3 times except one.

```cpp
// Count bits mod 3: if bit appears 3 times, it cancels. Remaining = single number.
int singleNumber(vector<int>& nums) {
    int ones = 0, twos = 0;
    for (int num : nums) {
        ones = (ones ^ num) & ~twos;
        twos = (twos ^ num) & ~ones;
    }
    return ones;
}
```

---

## Problem 2: Missing Number (LC #268) ⭐⭐⭐⭐

### Problem
Array contains n distinct numbers in range [0,n]. Find the missing one.

**Example:**
```
Input:  [3, 0, 1]
Output: 2
```

### All Approaches

**Approach 1: Math — Gauss Formula**
```cpp
int missingNumber(vector<int>& nums) {
    int n = nums.size();
    int expected = n * (n + 1) / 2;
    int actual = accumulate(nums.begin(), nums.end(), 0);
    return expected - actual;
}
```

**Approach 2: XOR ⭐**
> "XOR [0..n] with XOR of array. Pairs cancel. Missing number survives."

```cpp
int missingNumber(vector<int>& nums) {
    int result = nums.size();
    for (int i = 0; i < nums.size(); i++) result ^= i ^ nums[i];
    return result;
}
```

| Time: O(N) | Space: O(1) — both approaches |

---

## Problem 3: Number of 1 Bits (LC #191) ⭐⭐⭐

**Hamming Weight** — count set bits

### Approach 1: Right-shift loop O(32)
```cpp
int hammingWeight(uint32_t n) {
    int count = 0;
    while (n) { count += n & 1; n >>= 1; }
    return count;
}
```

### Approach 2: Brian Kernighan's — O(set bits) ⭐
> "n & (n-1) clears the LOWEST set bit. Loop until n = 0. Only iterates as many times as there are set bits."

```cpp
int hammingWeight(uint32_t n) {
    int count = 0;
    while (n) { n &= n - 1; count++; }  // Clear lowest set bit
    return count;
}
```

```
╔══════════════════════════════════════════════════════════════╗
║  WHY n & (n-1) clears lowest set bit:                       ║
║                                                              ║
║  n   = ...1 0 0 0 0  (some bits, then 1, then trailing 0s) ║
║  n-1 = ...0 1 1 1 1  (borrow propagates through trailing 0s)║
║  n&(n-1) = ...0 0 0 0 0  (lowest set bit and below cleared)  ║
╚══════════════════════════════════════════════════════════════╝
```

---

## Problem 4: Counting Bits (LC #338) ⭐⭐⭐

### Intuition
> "dp[i] = dp[i >> 1] + (i & 1). Right-shift removes lowest bit; the count is same as half the number plus whether current number is odd."

```cpp
vector<int> countBits(int n) {
    vector<int> dp(n + 1, 0);
    for (int i = 1; i <= n; i++)
        dp[i] = dp[i >> 1] + (i & 1);
    return dp;
}
```

| Time: O(N) | Space: O(N) |

---

## Problem 5: Reverse Bits (LC #190) ⭐⭐⭐

```cpp
uint32_t reverseBits(uint32_t n) {
    uint32_t result = 0;
    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>= 1;
    }
    return result;
}
```

**Divide & Conquer approach (cache-friendly for multiple calls):**
```cpp
uint32_t reverseBits(uint32_t n) {
    n = ((n & 0xffff0000) >> 16) | ((n & 0x0000ffff) << 16);
    n = ((n & 0xff00ff00) >> 8)  | ((n & 0x00ff00ff) << 8);
    n = ((n & 0xf0f0f0f0) >> 4)  | ((n & 0x0f0f0f0f) << 4);
    n = ((n & 0xcccccccc) >> 2)  | ((n & 0x33333333) << 2);
    n = ((n & 0xaaaaaaaa) >> 1)  | ((n & 0x55555555) << 1);
    return n;
}
```

---

## Problem 6: Sum of Two Integers Without + or - (LC #371) ⭐⭐⭐⭐

### Intuition
> "XOR gives the sum WITHOUT carries. AND shifted left gives the carries. Repeat until no more carries."

```
╔══════════════════════════════════════════════════════════════╗
║  a=5 (101), b=3 (011)                                       ║
║                                                              ║
║  Round 1:                                                    ║
║  XOR:   101 ^ 011 = 110  (sum without carry)               ║
║  AND<<1: (101 & 011) << 1 = (001) << 1 = 010  (carry)      ║
║                                                              ║
║  Round 2:                                                    ║
║  XOR:   110 ^ 010 = 100                                     ║
║  AND<<1: (110 & 010) << 1 = (010) << 1 = 100               ║
║                                                              ║
║  Round 3:                                                    ║
║  XOR:   100 ^ 100 = 000  (ans=8... wait that's wrong)       ║
║  Actually: 5+3=8=1000 ✓ ans is accumulated in a after loop  ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
int getSum(int a, int b) {
    while (b != 0) {
        unsigned carry = (unsigned)(a & b) << 1;  // Cast avoids UB for negative
        a ^= b;
        b = carry;
    }
    return a;
}
```

---

## Problem 7: Maximum XOR of Two Numbers in Array (LC #421) ⭐⭐⭐⭐⭐

**Binary Trie approach** (see `09_Trie.md` for full implementation)

### Approach 1: Greedy with prefix sets O(N × 32)

### Intuition
> "Build answer bit by bit from MSB. For each bit position, assume we CAN set it to 1. Check if prefix (our current answer | current bit) can be achieved: is there any pair in array whose XOR starts with this prefix?"

```
╔══════════════════════════════════════════════════════════════╗
║  Greedily: at each bit, try setting it to 1.                ║
║                                                              ║
║  If answer bit = 1: need two numbers whose XOR has that bit.║
║  Equivalently: need num1 ^ num2 = candidate_answer.         ║
║  Check: for any num in set, does (num ^ candidate) exist?   ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
int findMaximumXOR(vector<int>& nums) {
    int maxXOR = 0, mask = 0;
    
    for (int i = 31; i >= 0; i--) {
        mask |= (1 << i);
        unordered_set<int> prefixes;
        for (int num : nums) prefixes.insert(num & mask);
        
        int candidate = maxXOR | (1 << i);
        for (int prefix : prefixes) {
            if (prefixes.count(candidate ^ prefix)) { maxXOR = candidate; break; }
        }
    }
    return maxXOR;
}
```

| Time: O(N × 32) | Space: O(N) |

---

## Problem 8: Bitwise AND of Numbers Range (LC #201) ⭐⭐⭐⭐

### Problem
Find bitwise AND of all numbers in range [left, right].

**Example:**
```
Input:  left=5, right=7
Binary: 101, 110, 111
AND:    100 = 4
```

### Intuition
> "Common prefix of left and right. Any bit that DIFFERS between left and right must have been 0 in some number in the range → AND of range = common prefix. Shift both right until they're equal."

```cpp
int rangeBitwiseAnd(int left, int right) {
    int shift = 0;
    while (left != right) { left >>= 1; right >>= 1; shift++; }
    return left << shift;
}
```

---

## 🧠 When to Think About Bit Manipulation at Google

| Trigger phrase | Pattern to use |
|----------------|---------------|
| "O(1) space" with integers | XOR, bit tricks |
| "find the odd one out" | XOR cancellation |
| "powers of 2" | `n & (n-1) == 0` |
| "counting set bits" | Brian Kernighan |
| "maximum XOR" | Binary Trie or greedy prefix |
| "without + operator" | XOR + carry simulation |
| "range AND" | Common prefix via shifting |

## Bonus: Important Bit Tricks

```cpp
// Is power of 2?
bool isPowerOfTwo(int n) { return n > 0 && (n & (n-1)) == 0; }

// Isolate lowest set bit
int lowestBit(int n) { return n & (-n); }

// Count bits in range [1..n]
// Use Counting Bits DP approach above

// Two's complement trick: -n = ~n + 1
// So n & (-n) = n & (~n+1) = lowest set bit

// Swap without temp
a ^= b; b ^= a; a ^= b;  // Works but avoid (UB if a==b address)
```
