# 38 — Z-Algorithm

> **Recognize me when:** you need, for every position `i` of a string, the **length of the longest substring starting at `i` that matches a prefix** of the string — pattern matching, counting occurrences, distinct-prefix problems, string periodicity. Like KMP it's linear O(N), but often simpler to reason about for "match-against-prefix" tasks.

---

## The Idea

The **Z-array**: `z[i]` = length of the longest substring starting at `i` that is also a **prefix** of the whole string. (`z[0]` is conventionally 0 or n.) Build it in O(N) by reusing a "Z-box" `[l, r]` — the rightmost prefix-match window seen so far.

```mermaid
flowchart LR
    note["z[i] = how far s[i..] agrees with s[0..].<br/>The [l,r] window remembers the rightmost match so we can copy answers."]
```

> **The Z-box reuse:** if `i` falls inside a known matching window `[l, r]`, the value at the mirrored position `i - l` is a free lower bound for `z[i]` — only compare further when you'd run past `r`.

---

## Template — Build the Z-Array

```cpp
vector<int> buildZ(const string& s) {
    int len = s.size();
    vector<int> z(len, 0);
    int boxLeft = 0, boxRight = 0;  // current Z-box [boxLeft, boxRight]

    for (int i = 1; i < len; i++) {
        // If i falls inside the current Z-box, copy from the mirror position
        if (i < boxRight) {
            z[i] = min(boxRight - i, z[i - boxLeft]);
        }

        // Try to extend by direct character comparison
        while (i + z[i] < len && s[z[i]] == s[i + z[i]]) {
            z[i]++;
        }

        // If we extended past the current box, update the box
        if (i + z[i] > boxRight) {
            boxLeft = i;
            boxRight = i + z[i];
        }
    }

    return z;
}
```

```mermaid
flowchart TD
    A["i from 1..n-1"] --> B{"i < r (inside box)?"}
    B -->|yes| C["z[i] = min(r-i, z[i-l]) (mirror copy)"]
    B -->|no| D["z[i] = 0"]
    C --> E["extend z[i] by comparing chars"]
    D --> E
    E --> F{"i + z[i] > r?"}
    F -->|yes| G["update box l=i, r=i+z[i]"]
```

> **Why `min(r - i, z[i-l])`:** the mirror value is only trustworthy *inside* the current box; beyond `r` we know nothing, so cap at `r - i` and verify the rest by hand.

---

## Pattern Matching with Z

Concatenate `pattern + separator + text` (separator = a char in neither). Any position with `z[i] == pattern.length()` marks a match.

```cpp
vector<int> zSearch(const string& text, const string& pattern) {
    string combined = pattern + "#" + text;  // '#' must not appear in either
    vector<int> z = buildZ(combined);
    vector<int> matchPositions;
    int patLen = pattern.size();

    // Any position where z[i] == pattern length is a full match
    for (int i = patLen + 1; i < (int)combined.size(); i++) {
        if (z[i] == patLen) {
            matchPositions.push_back(i - patLen - 1);  // map back to text index
        }
    }

    return matchPositions;
}
```

```mermaid
flowchart LR
    note["Build Z over 'pat#text'. z[i] == |pat| ⇒ pattern occurs.<br/>Separator stops matches from bleeding pattern into text."]
```

---

## Z vs KMP — When to Reach for Which

| | Z-Algorithm | KMP |
|---|---|---|
| Core value | match length vs **prefix** at each index | longest prefix-suffix (LPS) |
| Intuition for matching | concatenate + read z values | failure-function fallback |
| Typical fit | counting prefix matches, distinct substrings | streaming search, periodicity |
| Complexity | O(N) | O(N + M) |

Both are linear; pick whichever framing is cleaner for the question.

---

## Recognition Signals

- "For each suffix, how much matches the prefix?"
- "Count occurrences of a pattern" via concatenation trick.
- "Number of distinct substrings / prefix-related counts."
- "String periodicity / borders" (alternative to KMP).
- Problems phrased around *matching against the prefix*.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Implement strStr() (LC #28) | Easy | Z search |
| Find occurrences of pattern | Easy/Medium | Concatenation + Z |
| Sum of Scores of Built Strings (LC #2223) | Hard | Direct Z-array sum |
| Shortest Palindrome (LC #214) | Hard | Z on `s + '#' + rev(s)` |
| Longest Common Prefix (prefix-match) | Easy | Z framing |

---

## Related Files
- Patterns: [KMP](37_KMP.md), [Rabin-Karp](39_Rabin_Karp.md), [Manacher](40_Manacher_Palindromes.md)
- Concepts: [Arrays and Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Arrays / Strings](../Problems/Arrays_Strings/README.md)
