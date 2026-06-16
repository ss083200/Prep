# Maximum XOR of Two Numbers — LC #421

**Pattern:** Bitwise Trie  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/)

---

## Problem Statement

Given an integer array `nums`, return the maximum XOR of any two elements.

### Examples

```
Input: nums = [3,10,5,25,2,8]   Output: 28  (5 XOR 25 = 28)
Input: nums = [14,70,53,83,49,91,36,80,92,51,66,70]   Output: 127
```

---

## 🔑 Hook
> "Build binary Trie (MSB→LSB). For each number, greedily pick the OPPOSITE bit at each level to maximize XOR."

---

## Approach 1 — Brute Force — O(N²)

Try all pairs. 

```cpp
int findMaximumXOR(vector<int>& nums) {
    int maxXor = 0;
    for (int i = 0; i < nums.size(); i++)
        for (int j = i + 1; j < nums.size(); j++)
            maxXor = max(maxXor, nums[i] ^ nums[j]);
    return maxXor;
}
```

| Time | Space |
|------|-------|
| O(N²) | O(1) |

---

## Approach 2 — Bit-by-bit Greedy with HashSet — O(32N)

For each bit position from MSB to LSB, try to set that bit in the answer. Use set to check if any pair achieves it.

```cpp
int findMaximumXOR(vector<int>& nums) {
    int maxXor = 0, mask = 0;
    
    for (int i = 31; i >= 0; i--) {
        mask |= (1 << i);  // Consider bits from MSB to current
        
        unordered_set<int> prefixes;
        for (int num : nums) prefixes.insert(num & mask);
        
        // Try to set this bit in answer
        int candidate = maxXor | (1 << i);
        
        for (int prefix : prefixes) {
            // If a XOR b = candidate, then a XOR candidate = b
            if (prefixes.count(prefix ^ candidate)) {
                maxXor = candidate;
                break;
            }
        }
    }
    
    return maxXor;
}
```

| Time | Space |
|------|-------|
| O(32 × N) = O(N) | O(N) |

---

## Approach 3 — Binary Trie — O(32N) ⭐ OPTIMAL

**Idea:** Store all numbers as 32-bit paths in a Trie (from MSB to LSB). For each number, traverse the Trie greedily picking the opposite bit at each level.

```cpp
struct TrieNode {
    TrieNode* children[2] = {};  // 0 and 1
};

int findMaximumXOR(vector<int>& nums) {
    TrieNode* root = new TrieNode();
    
    // Insert all numbers into binary trie
    for (int num : nums) {
        TrieNode* node = root;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            if (!node->children[bit])
                node->children[bit] = new TrieNode();
            node = node->children[bit];
        }
    }
    
    // For each number, find max XOR by greedily choosing opposite bit
    int maxXor = 0;
    for (int num : nums) {
        TrieNode* node = root;
        int currXor = 0;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            int want = 1 - bit;  // Opposite bit maximizes XOR
            
            if (node->children[want]) {
                currXor |= (1 << i);  // This bit contributes to XOR
                node = node->children[want];
            } else {
                node = node->children[bit];  // Forced to take same bit
            }
        }
        maxXor = max(maxXor, currXor);
    }
    
    return maxXor;
}
```

| Time | Space |
|------|-------|
| O(32 × N) = O(N) | O(32 × N) Trie nodes |

---

## Visual Dry Run — nums=[3, 10, 5, 25]

```
Binary: 3=00011, 10=01010, 5=00101, 25=11001

Trie after all inserts:
        root
       /    \
      0      1
     / \      \
    0   1      1
   / \   \      \
  0   1   0      0
 / \   \   \      \
 1  0   1   1      0
 |  |   |   |      |
 1  0   0   0      1

For num=5 (00101), find max XOR:
  bit4=0: want 1, have 1 → go 1, XOR bit set (10000)
  bit3=0: want 1, have 1 → go 1, XOR bit set (11000)
  bit2=1: want 0, have 0 → go 0, XOR bit set (11100)
  bit1=0: want 1, have 0 → forced go 0 (11100)
  bit0=1: want 0, have 1 → forced go 1 (11100)
  
  currXor = 11100 = 28 (5 XOR 25 = 28) ✓
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(N²) | O(1) | Try all pairs |
| HashSet | O(32N) | O(N) | Bit-by-bit greedy |
| Binary Trie | O(32N) | O(32N) | Greedy opposite bit |

---

## Similar Problems
- [Maximum XOR With Element From Array (LC #1707)](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/)
- [Count Pairs With XOR in Range (LC #1803)](https://leetcode.com/problems/count-pairs-with-xor-in-a-range/)

## Related Patterns
- [XOR Trie](../../Patterns/32_XOR_Trie.md)
