# 39 — Rabin–Karp (Rolling Hash)

> **Recognize me when:** you must compare many **substrings** for equality fast — pattern search, **duplicate substring** detection, "longest repeated substring," or comparing windows. A **rolling hash** turns each fixed-length window into a number you can update in O(1) as the window slides.

---

## The Idea

Treat a string as a number in some base. The hash of a window can be **rolled**: drop the leading character's contribution and add the new trailing character — O(1) per shift instead of O(L) re-hash. Equal hashes ⇒ *probable* match → verify to rule out collisions.

```mermaid
flowchart LR
    note["hash('abc') → slide → hash('bcd')<br/>= (hash('abc') − a·base²)·base + d. One window step = O(1)."]
```

> **Hash ≠ proof:** a matching hash is a *candidate*. Always confirm with a direct character comparison (or use double hashing) to avoid false positives from collisions.

---

## Template — Pattern Search (LC #28 style)

```cpp
vector<int> rabinKarp(const string& text, const string& pattern) {
    int textLen = text.size();
    int patLen = pattern.size();
    vector<int> matchPositions;
    if (patLen > textLen) return matchPositions;

    const long long BASE = 256, MOD = 1e9 + 7;

    // Precompute BASE^(patLen-1) mod MOD
    // This is the weight of the leftmost character in any window
    long long highPower = 1;
    for (int i = 0; i < patLen - 1; i++) {
        highPower = (highPower * BASE) % MOD;
    }

    // Compute hash for the pattern and the first window of text
    long long patternHash = 0;
    long long windowHash = 0;
    for (int i = 0; i < patLen; i++) {
        patternHash = (patternHash * BASE + pattern[i]) % MOD;
        windowHash = (windowHash * BASE + text[i]) % MOD;
    }

    // Slide the window across the text
    for (int i = 0; i <= textLen - patLen; i++) {
        // If hashes match, verify with actual character comparison
        if (patternHash == windowHash && text.compare(i, patLen, pattern) == 0) {
            matchPositions.push_back(i);
        }

        // Roll the window forward: remove leftmost char, add next char
        if (i < textLen - patLen) {
            // Subtract contribution of the departing character
            windowHash = (windowHash - text[i] * highPower % MOD + MOD) % MOD;
            // Shift left and add the new character entering from the right
            windowHash = (windowHash * BASE + text[i + patLen]) % MOD;
        }
    }

    return matchPositions;
}
```

```mermaid
flowchart TD
    Init["hash pattern + first window"] --> Cmp{"window hash == pattern hash?"}
    Cmp -->|yes| Verify["compare chars to confirm"]
    Cmp -->|no| Roll
    Verify --> Roll["roll: subtract left, multiply, add right"]
    Roll --> Next["next position"]
```

> **Modular subtraction guard `+ MOD`:** `winHash - text[i]*power` can go negative under modulo; add `MOD` before the final `% MOD` to keep it non-negative.

---

## Killer App — Longest Duplicate / Repeated Substring (LC #1044)

**Binary search on the length** L; for each L, hash every length-L window into a set and check for a collision. `O(N log N)` with rolling hashes.

```mermaid
flowchart LR
    note["Binary search L. For candidate L, roll-hash all windows into a hash set.<br/>A repeated hash (verified) ⇒ a duplicate of length L exists ⇒ try larger L."]
```

> **Why binary search works:** if a duplicate of length L exists, so does one of every length < L (its prefixes). The predicate "duplicate of length L exists" is monotonic — perfect for binary search.

---

## Reducing Collisions

- **Double hashing:** keep two independent (base, mod) pairs; treat windows equal only if *both* hashes match. Collision probability becomes negligible.
- **Large prime MOD** (~1e9+7 or 1e9+9) and a random base resist adversarial inputs.

---

## Rabin–Karp vs KMP/Z

| | Rabin–Karp | KMP / Z |
|---|---|---|
| Worst case | O(NM) (rare, collisions) | O(N + M) guaranteed |
| Average | O(N + M) | O(N + M) |
| Shines at | many windows / set-membership / 2D search | single exact pattern |
| Multi-pattern | hash all patterns into a set | Aho–Corasick |

Use Rabin–Karp when you need **set membership over substrings** or 2D pattern matching; use KMP/Z for guaranteed-linear single-pattern search.

---

## Recognition Signals

- "Longest duplicated / repeated substring."
- "Does substring X appear?" across many queries → hash set of hashes.
- "Find a repeated DNA sequence" (LC #187).
- 2D pattern matching (roll hashes across rows then columns).
- Comparing many fixed-length windows for equality.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Repeated DNA Sequences (LC #187) | Medium | Rolling hash set |
| Implement strStr() (LC #28) | Easy | Hash search |
| Longest Duplicate Substring (LC #1044) | Hard | Binary search + rolling hash |
| Distinct Echo Substrings (LC #1316) | Hard | Hash comparison |
| Longest Common Subpath (LC #1923) | Hard | Binary search + hashing |

---

## Related Files
- Patterns: [KMP](37_KMP.md), [Z-Algorithm](38_Z_Algorithm.md), [Sliding Window](02_Sliding_Window.md), [Binary Search](03_Binary_Search.md)
- Concepts: [Hash Tables](../Concepts/Hash_Tables.md), [Arrays and Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Hashing](../Problems/Hashing/README.md), [Arrays / Strings](../Problems/Arrays_Strings/README.md)
