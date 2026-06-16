# 40 — Manacher's Algorithm (Palindromes)

> **Recognize me when:** you must find the **longest palindromic substring**, **count all palindromic substrings**, or get the palindrome radius at every center — in **linear** O(N) time. Manacher beats the O(N²) expand-around-center approach by reusing mirror symmetry.

---

## The Idea

Every palindrome has a center. Expand-around-center is O(N²) because it redoes work. Manacher keeps the **rightmost palindrome** seen (`center`, `right`) and uses the **mirror** of the current position to seed each radius for free, expanding only when necessary.

```mermaid
flowchart LR
    note["Inside the current palindrome [center, right], position i mirrors i' = 2·center − i.<br/>p[i] starts from p[i'] (capped by the boundary), so we skip re-comparing."]
```

> **Handling even-length palindromes:** transform `s = "abba"` into `"^#a#b#b#a#$"`. Inserting `#` between every character (plus sentinels) makes *every* palindrome odd-length, so one uniform routine handles both cases.

---

## Template — Manacher

```cpp
string longestPalindrome(string s) {
    if (s.empty()) return "";

    // Step 1: Transform string with separators and sentinels
    // "abba" → "^#a#b#b#a#$"
    // This makes ALL palindromes odd-length and avoids bounds checks
    string transformed = "^";
    for (char ch : s) {
        transformed += '#';
        transformed += ch;
    }
    transformed += "#$";

    int len = transformed.size();
    vector<int> radius(len, 0);  // radius[i] = palindrome radius at center i

    int center = 0;  // center of the rightmost palindrome found so far
    int rightEdge = 0;  // right boundary of that palindrome

    for (int i = 1; i < len - 1; i++) {
        int mirror = 2 * center - i;  // position symmetric to i around center

        // Reuse previously computed info from the mirror position
        if (i < rightEdge) {
            radius[i] = min(rightEdge - i, radius[mirror]);
        }

        // Try to expand the palindrome centered at i
        while (transformed[i + radius[i] + 1] == transformed[i - radius[i] - 1]) {
            radius[i]++;
        }

        // If this palindrome extends past the current rightEdge, update
        if (i + radius[i] > rightEdge) {
            center = i;
            rightEdge = i + radius[i];
        }
    }

    // Step 2: Find the position with the maximum radius
    int maxRadius = 0;
    int maxCenter = 0;
    for (int i = 1; i < len - 1; i++) {
        if (radius[i] > maxRadius) {
            maxRadius = radius[i];
            maxCenter = i;
        }
    }

    // Map back from transformed index to original string index
    int startInOriginal = (maxCenter - maxRadius) / 2;
    return s.substr(startInOriginal, maxRadius);
}
```

```mermaid
flowchart TD
    A["i from 1..n-2"] --> B{"i < right?"}
    B -->|yes| C["p[i] = min(right-i, p[mirror])"]
    B -->|no| D["p[i] = 0"]
    C --> E["expand while chars match"]
    D --> E
    E --> F{"i + p[i] > right?"}
    F -->|yes| G["center=i, right=i+p[i]"]
```

> **Sentinels `^` and `$`:** distinct boundary characters guarantee the inner `while` loop stops at the ends without explicit index checks — they can never match each other.

---

## Counting Palindromic Substrings

In the transformed string, the number of palindromic substrings centered at `i` is `⌈p[i] / 2⌉` (or `(p[i] + 1) / 2`). Summing gives the **total count** (LC #647) in O(N).

```cpp
int countSubstrings(string s) {
    // ...build t and p[] as above...
    int total = 0;
    for (int i = 1; i < (int)p.size() - 1; i++)
        total += (p[i] + 1) / 2;
    return total;
}
```

---

## Manacher vs Expand-Around-Center vs DP

| Approach | Time | Space | When to use |
|---|---|---|---|
| Expand around center | O(N²) | O(1) | Simple, fine for N ≤ ~10³ |
| DP table `pal[i][j]` | O(N²) | O(N²) | Need all pairs / reuse |
| **Manacher** | **O(N)** | O(N) | Large N, longest/count palindromes |

> **Interview reality:** expand-around-center is usually accepted and far easier to code correctly under pressure. Reach for Manacher when N is large (≥ 10⁴–10⁵) or the problem explicitly wants linear time.

---

## Recognition Signals

- "Longest palindromic substring" with large input.
- "Count all palindromic substrings" in linear time.
- "Palindrome radius at every position."
- Anything needing per-center palindrome info quickly.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Longest Palindromic Substring (LC #5) | Medium | Manacher / expand |
| Palindromic Substrings count (LC #647) | Medium | Sum of radii |
| Shortest Palindrome (LC #214) | Hard | Prefix palindrome (KMP/Manacher) |
| Maximum Product of Palindrome Lengths (LC #1960) | Hard | Manacher + bitmask |

---

## Related Files
- Patterns: [KMP](37_KMP.md), [Z-Algorithm](38_Z_Algorithm.md), [Two Pointers](01_Two_Pointers.md), [Interval DP](51_DP_Interval.md)
- Concepts: [Arrays and Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Arrays / Strings](../Problems/Arrays_Strings/README.md)
