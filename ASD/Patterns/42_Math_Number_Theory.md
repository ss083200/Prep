# 42 — Math & Number Theory

> **Recognize me when:** a problem hinges on **primes, GCD/LCM, modular arithmetic, factorization, combinatorics, or fast exponentiation** — "count primes up to N," "answer mod 1e9+7," "nCr mod p," "GCD of array," "is it a happy/ugly number." These tools turn brute-force into near-constant or logarithmic time.

---

## The Idea

Number-theory problems reward knowing the right identity or sieve. A few reusable building blocks cover most interview math.

```mermaid
flowchart LR
    note["Sieve → all primes fast | GCD → simplify/combine | fast pow → x^n mod p in O(log n)<br/>modular inverse → division under mod | factorials → nCr mod p."]
```

---

## GCD / LCM (Euclid)

```cpp
long long gcd(long long a, long long b) {
    while (b) { a %= b; swap(a, b); }   // Euclid: gcd(a,b) = gcd(b, a mod b)
    return a;
}
long long lcm(long long a, long long b) {
    return a / gcd(a, b) * b;           // divide first to avoid overflow
}
```

> **`a / gcd * b`, not `a * b / gcd`:** dividing before multiplying keeps the intermediate from overflowing. C++17 also offers `std::gcd` / `std::lcm`.

---

## Sieve of Eratosthenes (all primes ≤ N)

```cpp
vector<int> sievePrimes(int n) {
    vector<bool> isPrime(n + 1, true);
    isPrime[0] = isPrime[1] = false;
    for (int i = 2; (long long)i * i <= n; i++)
        if (isPrime[i])
            for (int j = i * i; j <= n; j += i)   // start at i*i; smaller multiples done
                isPrime[j] = false;
    vector<int> primes;
    for (int i = 2; i <= n; i++) if (isPrime[i]) primes.push_back(i);
    return primes;
}
```

```mermaid
flowchart TD
    A["mark 2..n prime"] --> B["for each prime i (i·i ≤ n)"]
    B --> C["cross out i·i, i·i+i, ... (composites)"]
    C --> D["survivors are prime"]
    note["O(N log log N). Starting at i·i (not 2·i) skips already-marked multiples."]
```

---

## Fast Modular Exponentiation

```cpp
long long power(long long base, long long exp, long long mod) {
    long long result = 1; base %= mod;
    while (exp > 0) {
        if (exp & 1) result = result * base % mod;  // odd bit → multiply
        base = base * base % mod;                   // square the base
        exp >>= 1;                                  // next bit
    }
    return result;
}
```

> **O(log exp) via binary exponentiation:** square-and-multiply walks the exponent's bits. Essential for `x^n mod p`, modular inverse, and Rabin-Karp/hashing constants.

---

## Modular Inverse & nCr mod p (prime p)

By **Fermat's little theorem**, `a^(p-1) ≡ 1 (mod p)`, so `a⁻¹ ≡ a^(p-2) (mod p)`.

```cpp
const long long MOD = 1e9 + 7;
long long modInverse(long long a) { return power(a, MOD - 2, MOD); }

vector<long long> fact, invFact;
void buildFactorials(int n) {                 // precompute for many nCr queries
    fact.assign(n + 1, 1); invFact.assign(n + 1, 1);
    for (int i = 1; i <= n; i++) fact[i] = fact[i - 1] * i % MOD;
    invFact[n] = modInverse(fact[n]);
    for (int i = n; i > 0; i--) invFact[i - 1] = invFact[i] * i % MOD;
}
long long nCr(int n, int r) {
    if (r < 0 || r > n) return 0;
    return fact[n] * invFact[r] % MOD * invFact[n - r] % MOD;
}
```

```mermaid
flowchart LR
    note["Precompute fact[] and invFact[] once → each nCr mod p is O(1).<br/>Division under mod = multiply by modular inverse."]
```

> **Why a modular inverse:** you can't just divide under a modulus. Replacing `÷a` with `×a⁻¹ (mod p)` keeps results correct; Fermat gives the inverse in O(log p).

---

## Other Frequently Useful Facts

```cpp
// Count digits / digit sum, integer sqrt, factorization
long long countFactors(long long n) {          // trial division up to √n
    long long cnt = 0;
    for (long long i = 1; i * i <= n; i++)
        if (n % i == 0) cnt += (i == n / i) ? 1 : 2;
    return cnt;
}
```

- **Sum 1..n** = `n(n+1)/2`; **sum of squares** = `n(n+1)(2n+1)/6`.
- **GCD of a range** is associative → fold across the array.
- **Modular arithmetic** distributes over `+`, `−`, `×` (not `÷` directly — use inverse).

---

## Recognition Signals

- "Answer modulo 1e9+7" / huge numbers → modular arithmetic + fast pow.
- "Count primes / smallest prime factor up to N" → sieve.
- "Number of ways / combinations" → nCr mod p with factorials.
- "GCD / LCM of array," "reduce fraction," "coprime."
- "Happy/ugly/perfect number," "digit operations," "power of k."

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Count Primes (LC #204) | Medium | Sieve |
| Pow(x, n) (LC #50) | Medium | Fast exponentiation |
| GCD of Array / Strings (LC #1071) | Easy | Euclid |
| Unique Paths (LC #62) | Medium | nCr / DP |
| Super Pow (LC #372) | Medium | Modular exp |
| Ugly Number II (LC #264) | Medium | Multi-pointer merge |
| Excel Sheet Column Number (LC #171) | Easy | Base conversion |

---

## Related Files
- Patterns: [Bit Manipulation](41_Bit_Manipulation.md), [Divide & Conquer](43_Divide_and_Conquer.md), [DP: Fibonacci / Linear](44_DP_Fibonacci_Linear.md)
- Concepts: [Arrays and Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Math & Geometry](../Problems/Math_Geometry/README.md)
