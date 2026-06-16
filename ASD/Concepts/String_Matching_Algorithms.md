# String Matching Algorithms — KMP, Z Algorithm, Rolling Hash

> **Goal:** Understand the three foundational string matching algorithms that achieve O(N + M) time. Know when to use each, how the preprocessing works, and implement them from scratch in C++.

---

## 0. The Problem

Given a **text** T (length N) and a **pattern** P (length M), find all occurrences of P in T.

**Naive approach:** Try every starting position → O(N × M). We can do O(N + M).

```
Text:    a b c a b c a b d
Pattern: a b c a b d
         ↑ ↑ ↑ ↑ ↑ ✗  (mismatch at index 5)

Naive: restart from next position → wasteful!
Smart: we know "abcab" matched, so we can skip ahead using preprocessed info.
```

---

## 1. KMP (Knuth-Morris-Pratt)

### Core Idea
When a mismatch happens after matching some characters, we DON'T restart from scratch. The **failure function** (LPS array) tells us the longest proper prefix of the matched portion that is also a suffix — that's where we can safely resume.

### LPS Array (Longest Prefix Suffix)

```
Pattern:  a  b  c  a  b  d
Index:    0  1  2  3  4  5
LPS:      0  0  0  1  2  0

LPS[i] = length of longest proper prefix of P[0..i] that is also a suffix.

How to read it:
  LPS[4]=2 means P[0..4]="abcab" has "ab" as both prefix and suffix
  So if we mismatch at index 5, we can jump back to index 2 (LPS[4]=2)
  because we know P[0..1]="ab" already matches.
```

### Building the LPS Array — Step by Step

```
Pattern: a b c a b d
         0 1 2 3 4 5

Initialize: lps[0] = 0, len = 0, i = 1

i=1: P[1]='b' vs P[0]='a' → mismatch, len=0 → lps[1]=0, i++
i=2: P[2]='c' vs P[0]='a' → mismatch, len=0 → lps[2]=0, i++
i=3: P[3]='a' vs P[0]='a' → match! len=1, lps[3]=1, i++
i=4: P[4]='b' vs P[1]='b' → match! len=2, lps[4]=2, i++
i=5: P[5]='d' vs P[2]='c' → mismatch, len=2≠0 → len=lps[1]=0
     P[5]='d' vs P[0]='a' → mismatch, len=0 → lps[5]=0, i++

Result: [0, 0, 0, 1, 2, 0]
```

### Searching with KMP

```
Text:    a b c a b c a b d
Pattern: a b c a b d

Step 1: Compare T[0..4] with P[0..4] → match "abcab"
Step 2: T[5]='c' vs P[5]='d' → MISMATCH!
        Don't restart! j = lps[4] = 2
        We know T[3..4]="ab" = P[0..1], so continue from j=2

Step 3: T[5]='c' vs P[2]='c' → match!
        T[6]='a' vs P[3]='a' → match!
        T[7]='b' vs P[4]='b' → match!
        T[8]='d' vs P[5]='d' → match! → FOUND at index 3!

Visualization:
Position: 0 1 2 3 4 5 6 7 8
Text:     a b c a b c a b d
          a b c a b d         ← mismatch at 5
              a b c a b d     ← shift using LPS, match!
```

### C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> buildLPS(const string& pattern) {
    int m = pattern.size();
    vector<int> lps(m, 0);
    int len = 0;  // length of previous longest prefix-suffix
    int i = 1;
    
    while (i < m) {
        if (pattern[i] == pattern[len]) {
            len++;
            lps[i] = len;
            i++;
        } else {
            if (len != 0) {
                len = lps[len - 1];  // don't increment i!
            } else {
                lps[i] = 0;
                i++;
            }
        }
    }
    return lps;
}

vector<int> KMP(const string& text, const string& pattern) {
    int n = text.size(), m = pattern.size();
    vector<int> lps = buildLPS(pattern);
    vector<int> result;
    
    int i = 0, j = 0;  // i for text, j for pattern
    while (i < n) {
        if (text[i] == pattern[j]) {
            i++;
            j++;
        }
        
        if (j == m) {
            result.push_back(i - j);  // found match!
            j = lps[j - 1];           // continue searching
        } else if (i < n && text[i] != pattern[j]) {
            if (j != 0)
                j = lps[j - 1];
            else
                i++;
        }
    }
    return result;
}
```

---

## 2. Z Algorithm

### Core Idea
The **Z-array** for a string S stores: Z[i] = length of the longest substring starting at i that matches a prefix of S.

To search: concatenate `Pattern + "$" + Text` and compute Z-array. Any Z[i] == M means pattern found.

### Z-Array Example

```
String: a a b x a a b
Index:  0 1 2 3 4 5 6
Z:      - 1 0 0 3 1 0

Z[0] is undefined (or = length of string, we skip it)
Z[1]=1: S[1..]="abxaab" → prefix match "a" (length 1)
Z[2]=0: S[2..]="bxaab"  → 'b'≠'a', no prefix match
Z[3]=0: S[3..]="xaab"   → 'x'≠'a'
Z[4]=3: S[4..]="aab"    → matches prefix "aab" (length 3)
Z[5]=1: S[5..]="ab"     → matches prefix "a" (length 1)
Z[6]=0: S[6..]="b"      → 'b'≠'a'
```

### Pattern Search with Z-Array

```
Pattern: "abc"  Text: "xabcabcx"
Combined: "abc$xabcabcx"
           0123456789...

Z-array:  - 0 0 0 0 3 0 0 3 0 0 0
                         ↑       ↑
                    Z[5]=3=M   Z[8]=3=M
                    Found at text index 5-4=1 and 8-4=4

Formula: if Z[i] == M and i > M, then pattern found at text index (i - M - 1)
```

### Building Z-Array (Linear Time)

The key optimization: maintain a **Z-box** [L, R] — the rightmost interval where we know the string matches a prefix.

```
If i > R: compute Z[i] naively, update [L,R] if needed
If i ≤ R: we're inside a Z-box, so S[i..R] = S[i-L..R-L]
           k = i - L
           If Z[k] < R-i+1: Z[i] = Z[k] (fully inside Z-box)
           Else: start matching from R+1 onwards
```

### C++ Implementation

```cpp
vector<int> buildZArray(const string& s) {
    int n = s.size();
    vector<int> z(n, 0);
    int l = 0, r = 0;  // Z-box boundaries
    
    for (int i = 1; i < n; i++) {
        if (i < r) {
            z[i] = min(r - i, z[i - l]);
        }
        // Try to extend
        while (i + z[i] < n && s[z[i]] == s[i + z[i]]) {
            z[i]++;
        }
        // Update Z-box
        if (i + z[i] > r) {
            l = i;
            r = i + z[i];
        }
    }
    return z;
}

vector<int> zSearch(const string& text, const string& pattern) {
    string combined = pattern + "$" + text;
    vector<int> z = buildZArray(combined);
    vector<int> result;
    int m = pattern.size();
    
    for (int i = m + 1; i < (int)combined.size(); i++) {
        if (z[i] == m) {
            result.push_back(i - m - 1);
        }
    }
    return result;
}
```

---

## 3. Rolling Hash / Rabin-Karp

### Core Idea
Treat each substring as a **number** (hash). Compute hash of pattern, then slide a window across text computing hash in O(1) per step. On hash match, verify character-by-character to avoid false positives.

### How Rolling Hash Works

```
Treat string as base-B number (B = 31 or 131, usually):
  hash("abc") = a×B² + b×B¹ + c×B⁰

Rolling: to go from hash("abc") to hash("bcd"):
  Remove 'a': hash - a×B²
  Shift left:  × B
  Add 'd':     + d
  
  Or equivalently: hash("bcd") = (hash("abc") - a×B²) × B + d

All done mod a large prime to avoid overflow.
```

### Visualization

```
Text: "abcabcabd"   Pattern: "abcabd" (M=6)
B=31, MOD=1e9+7

Pattern hash: H_P = hash("abcabd")

Window slides:
  [abcabc]abd → hash ≠ H_P
  a[bcabca]bd → hash ≠ H_P  
  ab[cabcab]d → hash ≠ H_P
  abc[abcabd] → hash = H_P → verify characters → MATCH!

Key: each window hash computed in O(1) from previous!
```

### Double Hashing (Avoid False Positives)

```
Use TWO different (base, mod) pairs:
  Hash1: base=31,  mod=1e9+7
  Hash2: base=37,  mod=1e9+9

P(collision for one hash) ≈ 1/MOD ≈ 10⁻⁹
P(collision for both) ≈ 10⁻¹⁸ → effectively zero
```

### C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> rabinKarp(const string& text, const string& pattern) {
    int n = text.size(), m = pattern.size();
    if (m > n) return {};
    
    const long long MOD1 = 1e9 + 7, BASE1 = 31;
    const long long MOD2 = 1e9 + 9, BASE2 = 37;
    
    // Compute base^m mod — needed to subtract the leftmost character when sliding
    long long basePower1 = 1, basePower2 = 1;
    for (int i = 0; i < m; i++) {
        basePower1 = basePower1 * BASE1 % MOD1;
        basePower2 = basePower2 * BASE2 % MOD2;
    }
    
    // Hash the pattern using both hash functions
    long long patternHash1 = 0, patternHash2 = 0;
    for (char c : pattern) {
        patternHash1 = (patternHash1 * BASE1 + c) % MOD1;
        patternHash2 = (patternHash2 * BASE2 + c) % MOD2;
    }
    
    // Hash first window of text
    long long textHash1 = 0, textHash2 = 0;
    for (int i = 0; i < m; i++) {
        textHash1 = (textHash1 * BASE1 + text[i]) % MOD1;
        textHash2 = (textHash2 * BASE2 + text[i]) % MOD2;
    }
    
    vector<int> result;
    
    for (int i = 0; i <= n - m; i++) {
        // Check hash match
        if (textHash1 == patternHash1 && textHash2 == patternHash2) {
            // Verify (optional with double hash, but safe)
            if (text.substr(i, m) == pattern)
                result.push_back(i);
        }
        
        // Roll the hash forward: remove leftmost char, add next char
        if (i + m < n) {
            textHash1 = (textHash1 * BASE1 + text[i + m] - text[i] * basePower1 % MOD1 + MOD1) % MOD1;
            textHash2 = (textHash2 * BASE2 + text[i + m] - text[i] * basePower2 % MOD2 + MOD2) % MOD2;
        }
    }
    return result;
}
```

---

## 4. Comparison Table

| Algorithm | Preprocessing | Search | Space | Best For |
|-----------|--------------|--------|-------|----------|
| **KMP** | O(M) | O(N) | O(M) | Single pattern, streaming text |
| **Z Algorithm** | O(N+M) | Built-in | O(N+M) | Clean implementation, multiple uses |
| **Rabin-Karp** | O(M) | O(N) avg | O(1) | Multiple patterns, plagiarism detection |
| Naive | O(1) | O(NM) | O(1) | Very short patterns |

---

## 5. When to Use Which?

```
┌─────────────────────────────────────────────────────┐
│ DECISION GUIDE:                                      │
│                                                      │
│ Single pattern search?                               │
│   → KMP (most reliable, no false positives)         │
│   → Z Algorithm (simpler to code in contests)       │
│                                                      │
│ Multiple patterns to search?                         │
│   → Rabin-Karp (compute hash for each pattern)      │
│   → Aho-Corasick (see Advanced/ for full coverage)  │
│                                                      │
│ Need to find repeated substrings?                    │
│   → Rolling Hash (compare all substrings of len k)  │
│   → Z-Array (find periods, repeated prefixes)       │
│                                                      │
│ Streaming text (can't store all of T)?               │
│   → KMP (processes one char at a time)              │
└─────────────────────────────────────────────────────┘
```

---

## 6. Applications Beyond Simple Search

### KMP Applications
- Count occurrences of pattern in text
- Find the **period** of a string: smallest p where s[i] = s[i+p] → p = N - LPS[N-1]
- Check if string is a rotation of another: search P in T+T

### Z-Array Applications  
- Find all periods/borders of a string
- String compression: smallest repeating unit
- Longest palindromic prefix (reverse + Z-array trick)

### Rolling Hash Applications
- Longest common substring (binary search + hash set)
- Count distinct substrings of length K
- Palindrome checking (compare forward hash with reverse hash)
- Longest duplicate substring

---

## 7. Common Pitfalls

1. **KMP:** Don't increment `i` when falling back (`len = lps[len-1]`) — this is the key to linearity
2. **Z-Array:** Z[0] is undefined/unused — start loop from i=1
3. **Rolling Hash:** Always handle negative modular arithmetic: `(a - b % MOD + MOD) % MOD`
4. **Rolling Hash:** Use `long long` everywhere — intermediate products overflow `int`
5. **All:** Edge case when pattern longer than text → return empty immediately

---

## 8. Key Takeaways

- All three achieve **O(N + M)** by avoiding redundant comparisons
- **KMP** uses failure function to skip ahead on mismatch → "what prefix of pattern still matches?"
- **Z-Algorithm** computes "how far does this position match the prefix?" → versatile for many string problems
- **Rolling Hash** converts substring comparison to number comparison → O(1) per window
- For interviews: KMP is most commonly asked about; Z-algo is most elegant to code; Rolling Hash is most versatile for harder problems
