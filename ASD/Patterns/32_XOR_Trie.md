# 32 — XOR / Bitwise Trie

> **Recognize me when:** you must **maximize (or minimize) an XOR** between numbers, answer "max XOR with a given value," or query XOR pairs under constraints. Insert each number's **binary digits** into a trie (MSB→LSB) and greedily pick opposite bits. O(L) per query where L = bit-width (~32).

---

## The Idea

Store numbers as fixed-width binary in a **binary trie** (each node has children `0` and `1`). To **maximize** `x XOR y`, walk down trying to take the **opposite** bit of `x` at every step — opposite bits XOR to 1, the most valuable outcome at high positions.

```mermaid
flowchart TD
    root(( )) -->|1| a((1))
    root -->|0| b((0))
    a -->|0| c((0))
    a -->|1| d((1))
    note["For each bit of x, prefer the child = NOT bit(x).<br/>That sets the XOR bit to 1, greedily from the MSB."]
```

> **Greedy from the top bit:** a 1 at a higher bit outweighs all lower bits combined, so always grab the opposite bit first; only fall back to the same bit when the opposite child is missing.

---

## Template — Maximum XOR of Two Numbers (LC #421)

```cpp
class BitTrie {
    struct Node { Node* ch[2] = {}; };
    Node* root = new Node();
    static const int BITS = 31;                       // 0..30 for non-negative ints
public:
    void insert(int num) {
        Node* cur = root;
        for (int b = BITS; b >= 0; b--) {
            int bit = (num >> b) & 1;
            if (!cur->ch[bit]) cur->ch[bit] = new Node();
            cur = cur->ch[bit];
        }
    }
    int maxXorWith(int num) {                          // best XOR vs anything inserted
        Node* cur = root;
        int res = 0;
        for (int b = BITS; b >= 0; b--) {
            int bit = (num >> b) & 1;
            int want = bit ^ 1;                        // prefer opposite bit
            if (cur->ch[want]) { res |= (1 << b); cur = cur->ch[want]; }
            else                cur = cur->ch[bit];    // forced same bit
        }
        return res;
    }
};

int findMaximumXOR(vector<int>& nums) {
    BitTrie trie; int best = 0;
    for (int x : nums) trie.insert(x);
    for (int x : nums) best = max(best, trie.maxXorWith(x));
    return best;
}
```

```mermaid
flowchart TD
    Bit["for bit b from MSB to LSB"] --> Want{"opposite-bit child exists?"}
    Want -->|yes| Take["set XOR bit = 1, go opposite"]
    Want -->|no| Same["go same bit (XOR bit = 0)"]
    Take --> Next["next bit"]
    Same --> Next
```

> **Why MSB→LSB order matters:** the trie must branch on the **highest** bit first so the greedy "opposite bit" choice locks in the most significant winnable bit before lower ones.

---

## Variant — Maximum XOR With Element From Array (LC #1707)

Offline: sort queries by their value limit `m`, insert numbers ≤ `m` incrementally, then query the trie. This adds a **constraint** (`y ≤ m`) on which numbers are eligible.

```mermaid
flowchart LR
    note["Sort queries by limit m ascending.<br/>Insert array values ≤ m before answering each query → only valid y are in the trie."]
```

---

## Variant — Count Pairs With XOR in a Range (LC #1803)

Augment each trie node with a **count** of numbers passing through it; then count numbers whose XOR with `x` is `< high+1` minus `< low` using bit-by-bit traversal.

---

## Recognition Signals

- "Maximum / minimum XOR of any two numbers."
- "Max XOR of a query value with an array element (possibly constrained)."
- "Count pairs whose XOR lies in [low, high]."
- "Maximum XOR subarray" (combine with prefix-XOR — see Prefix Sum).
- Anything where bits should be decided **greedily from the MSB**.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Maximum XOR of Two Numbers in an Array (LC #421) | Medium | Core max-XOR trie |
| Maximum XOR With an Element From Array (LC #1707) | Hard | Offline + constraint |
| Count Pairs With XOR in a Range (LC #1803) | Hard | Count-augmented trie |
| Maximum Genetic Difference Query (LC #1938) | Hard | Trie + DFS + offline |

---

## Related Files
- Patterns: [Trie Operations](31_Trie_Operations.md), [Bit Manipulation](41_Bit_Manipulation.md), [Prefix Sum / Difference Array](04_Prefix_Sum_Difference_Array.md)
- Concepts: [Tries](../Concepts/Tries.md) (bitwise/XOR trie)
- Problems: [Tries](../Problems/Tries/README.md), [Bit Manipulation](../Problems/Bit_Manipulation/README.md)
