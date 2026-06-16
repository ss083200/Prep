# 37 — KMP (Knuth–Morris–Pratt)

> **Recognize me when:** you must find a **pattern** inside a **text** (substring search) in **linear** O(N + M) time, or exploit a string's **longest proper prefix that is also a suffix** (LPS / failure function) — string periodicity, shortest repeating unit, prefix-suffix overlaps. KMP never re-examines text characters.

---

## The Idea

Naïve search re-checks characters after a mismatch. KMP precomputes, for the **pattern**, an **LPS array**: `lps[i]` = length of the longest proper prefix of `pattern[0..i]` that is also a suffix. On a mismatch, jump the pattern pointer back to `lps[j-1]` instead of restarting — the text pointer never moves backward.

```mermaid
flowchart LR
    note["LPS tells you 'how much of the pattern you already matched still aligns'<br/>after a mismatch, so you skip re-comparing those characters."]
```

> **The whole trick is reuse:** a partial match already told you about overlapping prefix/suffix structure. LPS encodes exactly how far to fall back so no text character is compared twice.

---

## Step 1 — Build the LPS (Failure Function)

```cpp
vector<int> buildLPS(const string& pattern) {
    int patLen = pattern.size();
    vector<int> lps(patLen, 0);
    int matchLen = 0;  // length of the current longest prefix-suffix

    for (int i = 1; i < patLen; i++) {
        // On mismatch, fall back to the next-best prefix-suffix
        while (matchLen > 0 && pattern[i] != pattern[matchLen]) {
            matchLen = lps[matchLen - 1];
        }

        // If characters match, extend the prefix-suffix
        if (pattern[i] == pattern[matchLen]) {
            matchLen++;
        }

        lps[i] = matchLen;
    }

    return lps;
}
```

```mermaid
flowchart TD
    A["i scans pattern from 1"] --> B{"p[i] == p[len]?"}
    B -->|yes| C["len++, lps[i]=len"]
    B -->|no| D{"len > 0?"}
    D -->|yes| E["len = lps[len-1] (fall back)"]
    D -->|no| F["lps[i]=0"]
    E --> B
```

> **`len = lps[len-1]` on mismatch:** this is the same fallback idea applied while *building* the table — you shrink to the next-best prefix-suffix candidate rather than resetting to 0.

---

## Step 2 — Search the Text

```cpp
vector<int> kmpSearch(const string& text, const string& pattern) {
    vector<int> lps = buildLPS(pattern);
    vector<int> matches;
    int textLen = text.size();
    int patLen = pattern.size();
    int patIdx = 0;  // how much of the pattern is matched so far

    for (int textIdx = 0; textIdx < textLen; textIdx++) {
        // On mismatch, fall back using the LPS table
        while (patIdx > 0 && text[textIdx] != pattern[patIdx]) {
            patIdx = lps[patIdx - 1];
        }

        // If current characters match, advance in the pattern
        if (text[textIdx] == pattern[patIdx]) {
            patIdx++;
        }

        // Full pattern matched
        if (patIdx == patLen) {
            matches.push_back(textIdx - patLen + 1);
            patIdx = lps[patIdx - 1];  // continue for overlapping matches
        }
    }

    return matches;
}
```

```mermaid
flowchart LR
    note["Text pointer i moves forward only.<br/>On mismatch, pattern pointer j drops to lps[j-1]. Total work O(N+M)."]
```

---

## Beyond Search — LPS Tricks

- **Shortest repeating unit:** if `n % (n - lps[n-1]) == 0`, the string is `k` repeats of a block of length `n - lps[n-1]` (LC #459 Repeated Substring Pattern).
- **String period / borders:** the whole LPS chain `lps[n-1], lps[lps[n-1]-1], …` lists all borders.
- **Prefix function** is the backbone of the Aho–Corasick multi-pattern automaton.

---

## Recognition Signals

- "Find all occurrences of a pattern in a text" with strict linear time.
- "Does the string consist of repeated copies of a substring?"
- "Shortest period / smallest repeating unit."
- "Longest prefix that is also a suffix."
- Streaming/online matching where you can't move the text cursor back.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Implement strStr() (LC #28) | Easy | Core substring search |
| Repeated Substring Pattern (LC #459) | Easy | LPS period test |
| Shortest Palindrome (LC #214) | Hard | KMP on `s + '#' + rev(s)` |
| Longest Happy Prefix (LC #1392) | Hard | Direct LPS value |
| Find the Index of First Occurrence | Easy | strStr alias |

---

## Related Files
- Patterns: [Z-Algorithm](38_Z_Algorithm.md), [Rabin-Karp](39_Rabin_Karp.md), [Manacher](40_Manacher_Palindromes.md)
- Concepts: [Arrays and Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Arrays / Strings](../Problems/Arrays_Strings/README.md)
