# Reverse Bits / Number of 1 Bits — LC #190 / #191

**Pattern:** Bit Manipulation  
**Difficulty:** Easy  
**Companies:** Apple, Amazon, Google  
**Links:** [LC #190](https://leetcode.com/problems/reverse-bits/) / [LC #191](https://leetcode.com/problems/number-of-1-bits/)

---

## Number of 1 Bits (LC #191)

### Approach 1 — Check each bit

```cpp
int hammingWeight(uint32_t n) {
    int count = 0;
    while (n) {
        count += n & 1;
        n >>= 1;
    }
    return count;
}
```

### Approach 2 — Brian Kernighan's (clear lowest set bit) ⭐

```cpp
int hammingWeight(uint32_t n) {
    int count = 0;
    while (n) {
        n &= (n - 1);  // Removes lowest set bit
        count++;
    }
    return count;
}
```

---

## Reverse Bits (LC #190)

### Approach — Bit by Bit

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

---

## Missing Number (LC #268) — XOR variant

```cpp
int missingNumber(vector<int>& nums) {
    int xorAll = nums.size();  // XOR with n
    for (int i = 0; i < nums.size(); i++)
        xorAll ^= i ^ nums[i];
    return xorAll;
}
```

---

## Power of Two (LC #231)

```cpp
bool isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

---

## Key Bit Manipulation Tricks

| Operation | Code | Notes |
|-----------|------|-------|
| Check if bit i set | `n & (1 << i)` | |
| Set bit i | `n \| (1 << i)` | |
| Clear bit i | `n & ~(1 << i)` | |
| Toggle bit i | `n ^ (1 << i)` | |
| Clear lowest set bit | `n & (n-1)` | Brian Kernighan |
| Isolate lowest set bit | `n & (-n)` | |
| Check power of 2 | `n & (n-1) == 0` | |
| Count set bits | Brian Kernighan loop | O(set bits) |
