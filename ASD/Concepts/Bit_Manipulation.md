# Bit Manipulation — Concepts & Tricks

> **Goal:** Master bitwise operations, understand how numbers are represented in binary, and learn the essential tricks that appear repeatedly in interviews and competitive programming.

---

## 1. Binary Representation

```
Decimal 13 in binary:

  13 = 8 + 4 + 1 = 2³ + 2² + 2⁰

  Bit position: 7  6  5  4  3  2  1  0
  Value:        0  0  0  0  1  1  0  1  = 13

  Signed integers (32-bit): bit 31 = sign bit
    +13 = 00000000 00000000 00000000 00001101
    -13 = 11111111 11111111 11111111 11110011 (two's complement)
    
  Two's complement: -x = ~x + 1 (flip all bits, add 1)
```

---

## 2. The Six Bitwise Operators

```
┌────────┬────────┬─────────────────────────────────────────┐
│ Op     │ Symbol │ Truth Table / Meaning                   │
├────────┼────────┼─────────────────────────────────────────┤
│ AND    │   &    │ 1&1=1, 1&0=0, 0&0=0 (both set)        │
│ OR     │   |    │ 1|1=1, 1|0=1, 0|0=0 (either set)      │
│ XOR    │   ^    │ 1^1=0, 1^0=1, 0^0=0 (exactly one set) │
│ NOT    │   ~    │ ~1=0, ~0=1 (flip all bits)             │
│ LSHIFT │  <<    │ x<<k = x × 2ᵏ (shift left, fill 0s)   │
│ RSHIFT │  >>    │ x>>k = x / 2ᵏ (shift right)           │
└────────┴────────┴─────────────────────────────────────────┘

Example: 12 & 10 = 1100 & 1010 = 1000 = 8
         12 | 10 = 1100 | 1010 = 1110 = 14
         12 ^ 10 = 1100 ^ 1010 = 0110 = 6
```

---

## 3. Essential Tricks — The Top 15

### Check if bit i is set
```cpp
bool isSet = (n >> i) & 1;
// or: (n & (1 << i)) != 0
```

### Set bit i
```cpp
n |= (1 << i);
```

### Clear bit i
```cpp
n &= ~(1 << i);
```

### Toggle bit i
```cpp
n ^= (1 << i);
```

### Check if power of 2
```cpp
bool isPow2 = n > 0 && (n & (n-1)) == 0;
// n & (n-1) removes the lowest set bit
// Powers of 2 have exactly one set bit
// 8 = 1000, 7 = 0111 → 8 & 7 = 0000 ✓
```

### Remove lowest set bit
```cpp
n = n & (n - 1);
// 12 = 1100, 11 = 1011 → 1100 & 1011 = 1000
```

### Isolate lowest set bit
```cpp
int lowest = n & (-n);
// 12 = 1100, -12 = 0100 → 1100 & 0100 = 0100
// This works because -n = ~n + 1
```

### Count set bits (popcount)
```cpp
int count = __builtin_popcount(n);      // 32-bit
int count = __builtin_popcountll(n);    // 64-bit

// Manual:
int popcount(int n) {
    int count = 0;
    while (n) {
        n &= (n - 1);  // remove lowest set bit
        count++;
    }
    return count;
}
```

### Check if n is odd/even
```cpp
bool isOdd = n & 1;
bool isEven = !(n & 1);
```

### Multiply/divide by 2
```cpp
n << 1;  // × 2
n >> 1;  // ÷ 2 (integer division)
n << k;  // × 2ᵏ
```

### Swap without temp variable
```cpp
a ^= b;
b ^= a;
a ^= b;
// Works because x ^ x = 0 and x ^ 0 = x
```

### Get the rightmost differing bit of two numbers
```cpp
int diff = a ^ b;         // XOR shows where they differ
int rightmostDiff = diff & (-diff);  // isolate rightmost
```

### Turn off rightmost consecutive 1s
```cpp
n = ((n | (n-1)) + 1) & n;
// 1011100 → 1000000
```

### Check if all bits in range [i,j] are set
```cpp
int mask = ((1 << (j-i+1)) - 1) << i;
bool allSet = (n & mask) == mask;
```

### Next power of 2
```cpp
int nextPow2(int n) {
    n--;
    n |= n >> 1;
    n |= n >> 2;
    n |= n >> 4;
    n |= n >> 8;
    n |= n >> 16;
    return n + 1;
}
```

---

## 4. XOR — The Most Important Operation

```
XOR Properties:
  a ^ a = 0         (self-cancellation)
  a ^ 0 = a         (identity)
  a ^ b = b ^ a     (commutative)
  (a^b)^c = a^(b^c) (associative)

These make XOR incredibly useful:
```

### Classic: Find the single number (all others appear twice)
```cpp
int singleNumber(vector<int>& nums) {
    int result = 0;
    for (int n : nums) result ^= n;
    return result;
    // pairs cancel: a^a=0, leaving the single element
}
```

### Find two unique numbers (all others appear twice)
```cpp
pair<int,int> twoUnique(vector<int>& nums) {
    int xorAll = 0;
    for (int n : nums) xorAll ^= n;  // = a ^ b
    
    int diffBit = xorAll & (-xorAll);  // rightmost differing bit
    
    int group1 = 0, group2 = 0;
    for (int n : nums) {
        if (n & diffBit) group1 ^= n;
        else group2 ^= n;
    }
    return {group1, group2};
}
```

---

## 5. Bitmask — Using Integers as Sets

```
An integer with n bits represents a SUBSET of {0, 1, ..., n-1}

mask = 13 = 1101₂ represents the set {0, 2, 3}

Operations on sets:
  Union:        A | B
  Intersection: A & B
  Difference:   A & ~B
  Complement:   ~A & ((1<<n)-1)
  Add element:  mask | (1<<i)
  Remove elem:  mask & ~(1<<i)
  Has element:  (mask >> i) & 1
  Size:         __builtin_popcount(mask)
```

### Iterate over all subsets of a mask
```cpp
// All subsets of mask (including empty set)
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
    // process sub
}
// Don't forget to handle sub = 0 (empty set) separately if needed
```

### Enumerate all subsets of size k from n elements
```cpp
// All masks with exactly k bits set (from n bits)
for (int mask = (1 << k) - 1; mask < (1 << n); ) {
    // process mask
    int c = mask & (-mask);
    int r = mask + c;
    mask = (((r ^ mask) >> 2) / c) | r;
}
```

---

## 6. Common Interview Problems

| Problem | Key Insight |
|---------|------------|
| Single Number | XOR all elements |
| Missing Number [0..n] | XOR with indices 0..n |
| Reverse Bits | Swap progressively (divide & conquer on bits) |
| Counting Bits 0..n | dp[i] = dp[i>>1] + (i&1) |
| Power of 2 | n & (n-1) == 0 |
| Hamming Distance | popcount(a ^ b) |
| Subsets (bitmask) | Iterate 0 to 2ⁿ-1 |
| Maximum XOR | Trie-based greedy |

---

## 7. Bit DP Pattern

```cpp
// Traveling Salesman (bitmask DP)
// dp[mask][i] = min cost to visit cities in 'mask', ending at city i
// mask uses bits to represent which cities are visited

int n = cities.size();
vector<vector<int>> dp(1 << n, vector<int>(n, INT_MAX));
dp[1][0] = 0;  // start at city 0

for (int mask = 1; mask < (1 << n); mask++) {
    for (int u = 0; u < n; u++) {
        if (!(mask & (1 << u))) continue;
        if (dp[mask][u] == INT_MAX) continue;
        
        for (int v = 0; v < n; v++) {
            if (mask & (1 << v)) continue;  // already visited
            int newMask = mask | (1 << v);
            dp[newMask][v] = min(dp[newMask][v], dp[mask][u] + dist[u][v]);
        }
    }
}
```

---

## 8. Negative Numbers & Two's Complement

```
For 8-bit integers:
  +5 = 00000101
  -5 = 11111011 (flip all bits of 5, add 1)

Key facts:
  -1 = all 1s (11111111)
  INT_MIN = 10000000...0 (only sign bit set)
  INT_MAX = 01111111...1 (all except sign bit)
  
  -n = ~n + 1
  ~n = -(n+1)
  
  Careful with: n << 31 (undefined behavior if n is signed!)
  Use unsigned or cast: (1u << 31)
```

---

## 9. Built-in Functions (GCC/Clang)

```cpp
__builtin_popcount(x)    // count 1-bits in int
__builtin_popcountll(x)  // count 1-bits in long long
__builtin_clz(x)         // count leading zeros (undefined for 0!)
__builtin_ctz(x)         // count trailing zeros (undefined for 0!)
__builtin_ffs(x)         // find first set bit (1-indexed, 0 if x=0)
__builtin_parity(x)      // 1 if odd number of set bits, 0 if even
```

---

## 10. Key Takeaways

- Bit manipulation = O(1) set operations on integers
- **XOR** is the star: self-cancellation makes it perfect for finding unique elements
- `n & (n-1)` removes lowest set bit — checks power of 2, counts bits
- `n & (-n)` isolates lowest set bit — used in Fenwick trees, finding differences
- Bitmasks represent sets → enables subset enumeration and bitmask DP
- For 64-bit: use `1LL << k` (not `1 << k` which overflows for k ≥ 31)
- In interviews: if constraints say n ≤ 20, think bitmask DP immediately
