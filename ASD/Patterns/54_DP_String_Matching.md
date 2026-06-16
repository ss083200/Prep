# 54 — DP: String Matching (Wildcard, Regex, Word Break)

> **Recognize me when:** you match a string against a **pattern with special tokens** (`?`, `*`, `.`, `a*`) or **segment a string using a dictionary** — wildcard matching, regex matching, word break I/II. The state is `dp[i][j]` (how much of the text vs the pattern is matched) with **special-case transitions** for the wildcard/star tokens.

---

## The Idea

Like LCS, lay text along one axis and pattern along the other: `dp[i][j]` = does `text[0..i-1]` match `pattern[0..j-1]`? Ordinary characters match diagonally; the magic is in how `*` (and `.`/`?`) branch.

```mermaid
flowchart TD
    Cell["dp[i][j]: text[0..i-1] vs pattern[0..j-1]"]
    Cell --> Plain["plain char or ? / . : match 1 ↔ 1 (diagonal)"]
    Cell --> Star["* : match empty OR one-more-char (two branches)"]
```

> **`*` is the only hard part.** Everything else is a one-to-one character check. Get the two `*` branches right — "use it for nothing" vs "use it to absorb another character" — and these problems fall apart cleanly.

---

## Wildcard Matching (LC #44) — `?` any one char, `*` any sequence

```cpp
bool isMatch(string s, string p) {
    int n = s.size(), m = p.size();
    vector<vector<bool>> dp(n + 1, vector<bool>(m + 1, false));
    dp[0][0] = true;                                   // empty matches empty
    for (int j = 1; j <= m; j++)                       // '*' can match empty prefix
        if (p[j-1] == '*') dp[0][j] = dp[0][j-1];
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            if (p[j-1] == '*')
                dp[i][j] = dp[i-1][j]      // '*' absorbs s[i-1] (match one more)
                        || dp[i][j-1];     // '*' matches empty (use zero chars)
            else if (p[j-1] == '?' || p[j-1] == s[i-1])
                dp[i][j] = dp[i-1][j-1];   // single-char match (diagonal)
        }
    return dp[n][m];
}
```

```mermaid
flowchart LR
    note["Wildcard '*' = match empty (dp[i][j-1]) OR consume one char (dp[i-1][j]).<br/>'?' is a guaranteed single-char match → diagonal."]
```

---

## Regex Matching (LC #10) — `.` any one char, `a*` zero-or-more of `a`

Here `*` binds to the **preceding character**, so the branch checks whether that char matches.

```cpp
bool isMatch(string s, string p) {
    int n = s.size(), m = p.size();
    vector<vector<bool>> dp(n + 1, vector<bool>(m + 1, false));
    dp[0][0] = true;
    for (int j = 2; j <= m; j++)                       // patterns like a*, a*b* match empty
        if (p[j-1] == '*') dp[0][j] = dp[0][j-2];
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            if (p[j-1] == '*') {
                dp[i][j] = dp[i][j-2];                 // 'x*' as ZERO occurrences
                if (p[j-2] == '.' || p[j-2] == s[i-1]) // preceding char matches s[i-1]?
                    dp[i][j] = dp[i][j] || dp[i-1][j]; // 'x*' as one MORE occurrence
            } else if (p[j-1] == '.' || p[j-1] == s[i-1]) {
                dp[i][j] = dp[i-1][j-1];               // single match
            }
        }
    return dp[n][m];
}
```

```mermaid
flowchart LR
    note["Regex 'x*' = zero occurrences (dp[i][j-2]) OR,<br/>if x matches s[i-1], one more occurrence (dp[i-1][j]). Note '*' pairs with p[j-2]."]
```

> **Wildcard `*` vs regex `a*` — don't confuse them.** In wildcard, `*` is standalone (matches any run). In regex, `*` modifies the *previous* token, so you look back two cells (`dp[i][j-2]`) for the "zero occurrences" branch.

---

## Word Break (LC #139) — segment using a dictionary

`dp[i]` = can `s[0..i-1]` be split into dictionary words? Try every split point `j` where `dp[j]` is true and `s[j..i-1]` is a word.

```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    int n = s.size();
    vector<bool> dp(n + 1, false);
    dp[0] = true;                                       // empty prefix is breakable
    for (int i = 1; i <= n; i++)
        for (int j = 0; j < i; j++)
            if (dp[j] && dict.count(s.substr(j, i - j))) {
                dp[i] = true;                           // breakable up to i
                break;
            }
    return dp[n];
}
```

**Word Break II (LC #140)** returns *all* sentences → DFS + memoization (`unordered_map<int, vector<string>>`) over start indices to avoid recomputation.

```mermaid
flowchart LR
    note["dp[i] = OR over j < i of (dp[j] AND s[j..i-1] ∈ dict).<br/>For Word Break II, memoize the list of completions per start index."]
```

---

## The String-Matching Family

| Problem | Special token / rule |
|---|---|
| Wildcard Matching (#44) | `?` = one char, `*` = any run |
| Regular Expression Matching (#10) | `.` = one char, `x*` = zero+ of `x` |
| Word Break (#139) | dictionary segmentation (boolean) |
| Word Break II (#140) | all segmentations (DFS + memo) |
| Concatenated Words (#472) | word break over each word |

---

## Recognition Signals

- "Match string `s` against pattern `p`" with `*`, `?`, or `.`.
- "Can the string be segmented into dictionary words?"
- "Return all ways to break / interpret the string."
- Two-axis grid over text vs pattern with token-specific transitions.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Word Break (LC #139) | Medium | Dictionary segmentation |
| Wildcard Matching (LC #44) | Hard | `?` / `*` |
| Regular Expression Matching (LC #10) | Hard | `.` / `x*` |
| Word Break II (LC #140) | Hard | All segmentations |
| Concatenated Words (LC #472) | Hard | Word break per word |

---

## Related Files
- Patterns: [LCS Variants](47_DP_LCS_Variants.md), [Trie Operations](31_Trie_Operations.md), [Interval DP](51_DP_Interval.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md), [Arrays and Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)
