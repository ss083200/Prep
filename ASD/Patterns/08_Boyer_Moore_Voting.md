# 08 — Boyer-Moore Voting

> **Recognize me when:** you must find the **majority element** (appears more than ⌊n/2⌋ times) or elements appearing more than ⌊n/3⌋ times — in **O(n) time and O(1) space**. Brute force counts with a hashmap (O(n) space); Boyer-Moore needs only a candidate and a counter.

---

## The Idea (n/2 majority)

Keep one **candidate** and a **count**. Walking the array: matching element ⇒ `count++`; differing element ⇒ `count--`. When `count` hits 0, adopt the current element as the new candidate. Because the majority appears > n/2 times, it survives all the cancellations.

```mermaid
flowchart LR
    note["Pair up each majority element with a different one → they cancel.<br/>Majority (> n/2) outnumbers everything else combined → one survives."]
```

```mermaid
flowchart TD
    Start["candidate = ?, count = 0"] --> Step["for each x"]
    Step --> Z{"count == 0?"}
    Z -->|yes| New["candidate = x, count = 1"]
    Z -->|no| M{"x == candidate?"}
    M -->|yes| Inc["count++"]
    M -->|no| Dec["count--"]
    New --> Step
    Inc --> Step
    Dec --> Step
```

---

## Template — Majority Element (LC #169)

```cpp
int majorityElement(vector<int>& a) {
    int candidate = 0, count = 0;
    for (int x : a) {
        if (count == 0) candidate = x;       // adopt new candidate
        count += (x == candidate) ? 1 : -1;  // vote for / against
    }
    return candidate;                        // guaranteed to exist (> n/2)
}
```

> **Why it works:** every time `count` returns to 0, the elements seen so far have cancelled out pairwise. The true majority (> n/2) can't be fully cancelled, so it ends as the candidate. If existence isn't guaranteed, do a **second pass to verify** the candidate actually exceeds n/2.

---

## Extension — Majority Element II (> n/3, LC #229)

At most **two** elements can appear more than ⌊n/3⌋ times. Track **two** candidates and two counts; verify both at the end.

```cpp
vector<int> majorityThird(vector<int>& nums) {
    int candidate1 = 0, candidate2 = 1;  // two distinct initial values
    int count1 = 0, count2 = 0;

    // Phase 1: Find up to two candidates
    for (int num : nums) {
        if (num == candidate1) {
            count1++;
        } else if (num == candidate2) {
            count2++;
        } else if (count1 == 0) {
            candidate1 = num;
            count1 = 1;
        } else if (count2 == 0) {
            candidate2 = num;
            count2 = 1;
        } else {
            // Cancel one vote from each candidate
            count1--;
            count2--;
        }
    }

    // Phase 2: Verify candidates (counts above are NOT actual frequencies)
    count1 = 0;
    count2 = 0;
    for (int num : nums) {
        if (num == candidate1) count1++;
        else if (num == candidate2) count2++;
    }

    vector<int> result;
    if (count1 > (int)nums.size() / 3) result.push_back(candidate1);
    if (count2 > (int)nums.size() / 3) result.push_back(candidate2);
    return result;
}
```

```mermaid
flowchart LR
    note["> n/3 → at most 2 such elements (3·(n/3) = n).<br/>Generalizes: > n/k → at most k−1 candidates."]
```

> **Generalization:** "elements appearing more than n/k times" ⇒ track **k−1 candidates**, decrement all when a new distinct element arrives, then verify each candidate.

---

## Recognition Signals

- "Element appearing more than n/2 (or n/3) times."
- Required **O(1) space** (rules out hashmap counting).
- "Find the majority/dominant element guaranteed to exist."
- Stream processing where you can't store all counts.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Majority Element (LC #169) | Easy | > n/2, single candidate |
| Majority Element II (LC #229) | Medium | > n/3, two candidates |
| Check If a Number Is Majority (LC #1150) | Easy | Verify via binary search |

---

## Related Files
- Patterns: [Two Pointers](01_Two_Pointers.md), [Bit Manipulation](41_Bit_Manipulation.md) (XOR for single number)
- Concepts: [Hash Tables](../Concepts/Hash_Tables.md), [Arrays & Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Arrays & Strings](../Problems/Arrays_Strings/README.md)
