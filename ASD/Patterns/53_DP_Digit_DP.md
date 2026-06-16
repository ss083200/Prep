# 53 — DP: Digit DP

> **Recognize me when:** you must **count numbers in a range `[L, R]`** satisfying a **digit-based property** — digit sum constraints, "no two equal adjacent digits," "contains digit 7," "at most K distinct digits," "numbers ≤ N with property P." Brute force over the range is too slow; digit DP builds numbers **digit by digit** with a "tight" boundary flag.

---

## The Idea

Count valid numbers `≤ N` by filling digits left-to-right. Carry two key pieces of state:
- **`pos`** — which digit position you're filling.
- **`tight`** — are you still bounded by `N`'s prefix? If yes, the current digit can't exceed `N`'s digit here.

Then `answer(L, R) = f(R) − f(L − 1)`.

```mermaid
flowchart TD
    Start["fill digits MSB → LSB"] --> Tight{"tight? (prefix equals N's prefix)"}
    Tight -->|yes| Limit["this digit ∈ [0 .. N's digit]; choosing the max keeps tight"]
    Tight -->|no| Free["this digit ∈ [0 .. 9] freely"]
    Limit --> Next["recurse to next position"]
    Free --> Next
```

> **The `tight` flag is the whole trick.** While tight, you're "hugging" the upper bound `N`, so digits are capped. The moment you place a digit *less* than `N`'s digit, you become free (`tight = false`) and every lower position can be 0–9. Forgetting to relax `tight` is the classic bug.

---

## Template — Count Numbers ≤ N With a Property

```cpp
string num;                 // N as a string
int memo[20][/*state*/180][2];   // [pos][propertyState][tight]

int dp(int pos, int stateVal, bool tight) {
    if (pos == (int)num.size())
        return isValid(stateVal) ? 1 : 0;          // reached a full number
    if (!tight && memo[pos][stateVal][0] != -1)    // memoize only when not tight
        return memo[pos][stateVal][0];

    int limit = tight ? (num[pos] - '0') : 9;      // cap if still bounded
    int total = 0;
    for (int d = 0; d <= limit; d++) {
        bool nextTight = tight && (d == limit);    // stay tight only if d hits the cap
        total += dp(pos + 1, transition(stateVal, d), nextTight);
    }
    if (!tight) memo[pos][stateVal][0] = total;    // safe to cache (independent of N)
    return total;
}

int countUpTo(string N) {
    num = N;
    memset(memo, -1, sizeof(memo));
    return dp(0, /*initial state*/0, true);
}
// answer for [L, R]: countUpTo(R) − countUpTo(L-1)
```

```mermaid
flowchart LR
    note["Memoize ONLY the !tight states: when tight, the digit limit depends on N,<br/>so the cached value wouldn't be reusable across different prefixes."]
```

> **Memoize only when `!tight`.** Tight states depend on `N`'s specific prefix and occur at most once per position, so caching them is both unnecessary and *wrong* (they'd pollute results). Cache the free states — those recur many times.

---

## Worked Example — Numbers At Most N Given Digit Set (LC #902)

Count positive integers ≤ N built only from an allowed digit set. Combines `tight` with a "have we started the number yet" (leading-zero) flag.

```cpp
int atMostNGivenDigitSet(vector<string>& digits, int n) {
    string N = to_string(n);
    int len = N.size(), D = digits.size(), ans = 0;
    // 1) numbers with FEWER digits than N: free choice, any length 1..len-1
    for (int l = 1; l < len; l++) ans += pow(D, l);
    // 2) numbers with EXACTLY len digits, staying ≤ N (the tight walk)
    for (int i = 0; i < len; i++) {
        bool hasEqual = false;
        for (auto& ds : digits) {
            char c = ds[0];
            if (c < N[i]) ans += pow(D, len - i - 1);   // free for the rest
            else if (c == N[i]) hasEqual = true;        // stay tight, continue
        }
        if (!hasEqual) return ans;                      // can't match N's digit → stop
    }
    return ans + 1;                                     // +1 for N itself
}
```

---

## Common State Dimensions

| Extra state | Used for |
|---|---|
| `tight` (required) | staying ≤ N |
| `started` / leading-zero | ignoring leading zeros (length-varying counts) |
| running digit sum | "digit sum = K / divisible by K" |
| last digit | "no equal adjacent," "non-decreasing digits" |
| count of distinct digits / bitmask | "at most K distinct digits" |
| remainder mod K | "number divisible by K" |

> **Add only the state you need.** Each extra dimension multiplies the table size. Identify the *minimal* property state (often a small sum, last digit, or mask) to keep `memo` tractable.

---

## Recognition Signals

- "Count numbers in `[L, R]`" with a digit/length/divisibility property.
- "How many integers ≤ N have …" (digit sum, no repeated digit, contains/avoids a digit).
- Range is huge (up to 10¹⁸) so you can't iterate it directly.
- Property depends on the **digits**, not the value as a whole.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Numbers At Most N Given Digit Set (LC #902) | Hard | Digit set + tight |
| Count Numbers with Unique Digits (LC #357) | Medium | Distinct digits (combinatorial/DP) |
| Non-negative Integers w/o Consecutive Ones (LC #600) | Hard | Binary digit DP |
| Count of Integers (LC #2719) | Hard | Digit-sum range |
| Digit sum / divisibility counts (GFG) | Hard | Sum / mod state |
| Rotated Digits (LC #788) | Medium | Per-digit validity |

---

## Related Files
- Patterns: [Bitmask DP](52_DP_Bitmask.md), [Math & Number Theory](42_Math_Number_Theory.md), [DP Fibonacci/Linear](44_DP_Fibonacci_Linear.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md), [Math & Geometry](../Problems/Math_Geometry/README.md)
