# Probability & Expected Value in CP

> **Goal:** Understand probability and expected value concepts that appear in competitive programming — from basic counting to linearity of expectation, geometric series, and probabilistic DP. Many "expected number of operations" problems become easy once you know the tricks.

---

## 0. What Is This & Why Should You Care?

**What is Probability & Expected Value?**

Probability measures how LIKELY an event is (a number between 0 and 1). Expected value is the "average outcome" if you repeated a random experiment infinitely many times. If you roll a die, the expected value is 3.5 — you'll never actually roll 3.5, but over thousands of rolls, your average will converge to it.

In CP, you're rarely asked "what's the probability of X?" in isolation. Instead, you're asked "what's the EXPECTED number of steps/operations/time until Y happens?" — and these problems have elegant mathematical solutions.

**Why does this matter for CP/DSA?**

1. **"Expected value" problems appear in every major contest.** Codeforces regularly has Div2-D or Div1-B problems involving expected values. They look scary but often have clean solutions using one key technique: linearity of expectation.

2. **Linearity of expectation is a SUPERPOWER.** It lets you decompose a complex expected value into a sum of simple probabilities. The shocking thing: it works even when events are DEPENDENT. This one insight solves 80% of probability CP problems.

3. **Probabilistic DP** combines dynamic programming with probability — the transitions become weighted by probabilities. If you can do DP, you can do probabilistic DP.

4. **Modular probability** — many CP problems ask for expected values "mod 10⁹+7" (representing fractions as modular inverses). This connects probability to modular arithmetic.

**When will you use this?**

- **"Expected number of operations to achieve X"** → Geometric distribution (1/p) or phase-based analysis
- **"Expected number of random picks to collect all items"** → Coupon Collector (≈ n·ln(n))
- **"What is the expected number of inversions after random swaps?"** → Linearity of expectation + indicator variables
- **"Random walk: expected steps to reach target?"** → Probabilistic DP or system of equations
- **"Print expected value mod 10⁹+7"** → Compute fraction, use modular inverse for denominator
- **"Probability of winning a game with random moves"** → DP on game states with probabilities

**The key mental shift:** Don't think about tracking all possible outcomes. Instead, DECOMPOSE the expected value into independent contributions using indicator variables, then sum them. This converts a complex problem into many simple "what's the probability of this one specific thing?" subproblems.

---

## 1. Probability Basics

```
┌──────────────────────────────────────────────────────────────┐
│ P(event) = favorable outcomes / total outcomes               │
│                                                              │
│ 0 ≤ P(A) ≤ 1                                               │
│ P(certain event) = 1                                        │
│ P(impossible event) = 0                                     │
│ P(not A) = 1 - P(A)          ← complement                  │
│ P(A or B) = P(A) + P(B) - P(A and B)  ← inclusion-excl.   │
│ P(A and B) = P(A) × P(B|A)  ← chain rule                  │
│                                                              │
│ Independent events: P(A and B) = P(A) × P(B)               │
│ Mutually exclusive: P(A and B) = 0                          │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. Expected Value — The Most Important Concept

```
E[X] = Σ xᵢ × P(X = xᵢ)   (weighted average of all outcomes)

Example: Fair die roll
  E[X] = 1×(1/6) + 2×(1/6) + 3×(1/6) + 4×(1/6) + 5×(1/6) + 6×(1/6) = 3.5

Example: Coin flip (1 for heads, 0 for tails)
  E[X] = 1×(1/2) + 0×(1/2) = 0.5
```

---

## 3. Linearity of Expectation — The CP Superpower

> **🔑 KEY INSIGHT:** E[X + Y] = E[X] + E[Y] **ALWAYS** — even if X, Y are dependent!

```
This is the single most powerful tool in probabilistic CP.
You DON'T need independence! Just decompose into indicator variables.

Example: Expected number of fixed points in a random permutation of n elements.

  Let Xᵢ = 1 if element i is in position i, 0 otherwise.
  Total fixed points X = X₁ + X₂ + ... + Xₙ
  
  E[X] = E[X₁] + E[X₂] + ... + E[Xₙ]     (linearity!)
       = P(X₁=1) + P(X₂=1) + ... + P(Xₙ=1)
       = 1/n + 1/n + ... + 1/n
       = n × (1/n) = 1
       
  The expected number of fixed points is ALWAYS 1, regardless of n!
  (Even though the Xᵢs are NOT independent)
```

### Template: Indicator Random Variables

```
To find E[something]:
  1. Decompose into sum of indicator variables Xᵢ ∈ {0, 1}
  2. E[Xᵢ] = P(Xᵢ = 1) = probability of "event i" happening
  3. E[X] = Σ E[Xᵢ] = Σ P(event_i)

This avoids complicated joint probability calculations!
```

---

## 4. Geometric Distribution — "Expected Tries Until Success"

```
If each trial succeeds with probability p (independent):
  Expected number of trials until first success = 1/p

Proof: E[X] = 1×p + 2×(1-p)×p + 3×(1-p)²×p + ...
       E[X] = p × Σ k×(1-p)^(k-1) = 1/p

┌───────────────────────────────────────────────────────────────┐
│ CLASSIC CP PATTERN:                                            │
│                                                                │
│ "Expected number of random operations to achieve X"           │
│  → Break into phases, each with its own success probability  │
│  → E[total] = Σ (1/pᵢ) for each phase                       │
└───────────────────────────────────────────────────────────────┘
```

### Example: Coupon Collector Problem

```
How many random draws (with replacement) to collect all n distinct coupons?

Phase 1: Get 1st new coupon. P(success) = n/n = 1.     E = 1
Phase 2: Get 2nd new coupon. P(success) = (n-1)/n.     E = n/(n-1)
Phase 3: Get 3rd new coupon. P(success) = (n-2)/n.     E = n/(n-2)
...
Phase n: Get last coupon. P(success) = 1/n.             E = n/1 = n

E[total] = n/n + n/(n-1) + n/(n-2) + ... + n/1
         = n × (1 + 1/2 + 1/3 + ... + 1/n)
         = n × Hₙ  ≈  n × ln(n) + 0.577n

For n=100: ≈ 518 draws expected
```

---

## 5. Expected Value with DP

> Many CP problems combine DP with expected value. The state is the same, but transitions multiply by probability.

### Example: Expected steps in random walk

```
Problem: Start at position 0. Each step: +1 with prob 1/2, -1 with prob 1/2.
         Expected steps to reach position n (absorbing barrier).

Let E[i] = expected steps to reach n from position i.
  E[n] = 0 (already there)
  E[i] = 1 + 0.5 × E[i+1] + 0.5 × E[i-1]  for 0 < i < n
  E[0] = 1 + E[1]  (reflecting barrier or absorbing at 0)

Solving: E[i] = n² - i²  (for absorbing barriers at 0 and n)
```

### General DP with probabilities

```cpp
// Expected value DP template
// dp[state] = expected value (cost/steps) from this state to goal
// dp[goal] = 0

// For each state s with transitions to s1, s2, ... with probs p1, p2, ...:
//   dp[s] = cost(s) + p1×dp[s1] + p2×dp[s2] + ...

// Example: Expected dice rolls to go from 0 to n (move forward by roll amount)
vector<double> expectedRolls(int n) {
    vector<double> dp(n + 1, 0);
    for (int i = n - 1; i >= 0; i--) {
        dp[i] = 1;  // one roll
        int valid = min(6, n - i);  // faces that don't overshoot
        for (int face = 1; face <= valid; face++)
            dp[i] += dp[i + face] / 6.0;
        // If some faces overshoot, we stay (wasted roll probability):
        dp[i] /= (valid / 6.0);  // adjust for wasted rolls
    }
    return dp;
}
```

---

## 6. Probability Modular Arithmetic

> In CP, expected values are often asked "mod 10⁹+7". This means computing fractions modulo a prime.

```
P = a/b mod p  →  P = a × b⁻¹ mod p  (modular inverse of denominator)

Example: probability 3/7 mod (10⁹+7)
  = 3 × 7⁻¹ mod (10⁹+7)
  = 3 × 7^(10⁹+5) mod (10⁹+7)  [Fermat's theorem]
  = 3 × 142857144 mod (10⁹+7)
  = 428571432
```

```cpp
// Expected value computation mod prime
const long long MOD = 1e9 + 7;

// P(event) = numerator/denominator → store as numerator * inv(denominator) mod MOD
long long probMod(long long num, long long den) {
    return num % MOD * power(den % MOD, MOD - 2, MOD) % MOD;
}
```

---

## 7. Conditional Probability & Bayes' Theorem

```
P(A|B) = P(A ∩ B) / P(B)

Bayes' Theorem:
  P(A|B) = P(B|A) × P(A) / P(B)

Law of Total Expectation:
  E[X] = Σ E[X|Yᵢ] × P(Yᵢ)   (condition on all possible Yᵢ)

Example in CP:
  "What's the expected score IF you pass the first round?"
  E[score | pass] = Σ s × P(score=s | pass)
```

---

## 8. Common CP Probability Problems

### Expected inversions after random swaps

```
Linearity of expectation: E[inversions] = Σ P(pair (i,j) is inverted)
For each pair independently calculate probability of being inverted.
```

### Random walks on graphs (Markov chains)

```
Set up E[v] = expected steps to reach target from vertex v.
For each non-target v:
  E[v] = 1 + (1/degree(v)) × Σ E[neighbor]

This gives a system of linear equations. Solve with Gaussian elimination
or DP (if graph is a DAG or tree).
```

### Randomized algorithms analysis

```
Expected time of randomized quicksort:
  Each pair (i,j) contributes comparison with P = 2/(j-i+1)
  E[comparisons] = Σᵢ Σⱼ₌ᵢ₊₁ 2/(j-i+1) = 2n×Hₙ - 2n ≈ 2n ln n
```

---

## 9. Useful Formulas & Series

```
Geometric series: Σ r^k for k=0..∞ = 1/(1-r)  when |r| < 1
  → E[geometric(p)] = Σ k×(1-p)^(k-1)×p = 1/p

Harmonic series: Hₙ = 1 + 1/2 + 1/3 + ... + 1/n ≈ ln(n) + γ
  where γ ≈ 0.5772 (Euler-Mascheroni constant)

Expected max of n uniform [0,1] random variables = n/(n+1)
Expected min of n uniform [0,1] random variables = 1/(n+1)

Variance: Var(X) = E[X²] - (E[X])²
  Var(X+Y) = Var(X) + Var(Y)  (if independent)
```

---

## 10. Summary — Quick Reference

```
┌─────────────────────────────────────────────────────────────────┐
│ TECHNIQUE                  │ WHEN TO USE                        │
├─────────────────────────────────────────────────────────────────┤
│ Linearity of expectation   │ Sum of indicator variables         │
│ E = 1/p (geometric)        │ Expected tries until success       │
│ Coupon collector = n×Hₙ    │ Collect all n items randomly      │
│ DP with probabilities      │ Expected steps in state machine   │
│ Modular fractions          │ "Answer mod 10⁹+7"               │
│ Conditional + total exp.   │ Condition on first step/event     │
│ Indicator variables        │ Decompose complex E into simple P │
└─────────────────────────────────────────────────────────────────┘
```

---

## Related Topics

- [Modular Arithmetic](./Modular_Arithmetic.md) — fractions mod prime
- [Combinatorics](./Combinatorics.md) — counting favorable outcomes
- [Number Theory](./Number_Theory.md) — modular inverse for probabilities
