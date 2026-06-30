# 🔗 Design a URL Shortener (bit.ly / TinyURL)

> **Goal:** turn a long URL into a short code (`https://sho.rt/g9`), redirect that code back to the original, make repeated shortening of the same URL **idempotent**, and support optional **custom aliases** — all in O(1).

This is the friendliest "design a system" problem because the core fits in a hash map, yet it opens every interesting scaling conversation: how do you generate unique short codes, how do you avoid collisions, and how do you scale reads to billions of redirects. The heart of it is **base-62 encoding of a unique number**.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Long URL** | The original, possibly huge, link. |
| **Short code** | The tiny tail, e.g. `g9`, that identifies it. |
| **Short URL** | `domain + code`, e.g. `https://sho.rt/g9`. |
| **Base-62** | Encoding a number using `0-9 a-z A-Z` (62 symbols) to make codes short. |
| **Idempotent** | Shortening the same long URL again returns the *same* short code. |
| **Custom alias** | A user-chosen code (`/summer`) instead of a generated one. |
| **Expand / resolve** | Look up the long URL from a short code (the redirect). |

One sentence: **assign each URL a unique number, base-62 encode it into a short code, and keep two maps (code↔URL) for O(1) shorten and expand.**

---

# LEVEL 1 — Beginner: why base-62 of a counter?

The simplest unique id is an auto-incrementing counter: 1001, 1002, 1003… But `https://sho.rt/1000000000` isn't short. So we **encode the number in base-62** using digits + lowercase + uppercase:

- Base-10 uses 10 symbols → 9 digits cover ~1 billion.
- Base-62 uses 62 symbols → just **6 characters** cover ~57 billion (`62^6`).

```mermaid
flowchart LR
    A[long URL] --> B[assign next number e.g. 1001]
    B --> C[base62 encode -> g9]
    C --> D[short URL https://sho.rt/g9]
```

**Reading the diagram.** Three steps: take the long URL, give it the next unique *number*, then compress that number into a short string with base-62. Because the number is unique, the code is unique — **no collision checking needed** for generated codes. Expanding just reverses the last hop: code → number's stored URL.

### Why not hash the URL (MD5/SHA) and take the first few chars?

You *can*, and some systems do — but truncated hashes **collide**, so you must check-and-retry. A counter + base-62 is collision-free by construction, which is why it's the textbook answer. (Trade-off: a counter reveals volume/ordering; a hash hides it.)

---

# LEVEL 2 — Intermediate: data model and the two maps

```mermaid
classDiagram
    class UrlShortener {
      -counter : long
      -shortToLong : map
      -longToShort : map
      +shorten(url) string
      +expand(shortUrl) string
      +shortenCustom(url, alias) bool
      -encode(n) string
    }
```

**Reading the diagram.** One class holds:

- `counter` — the source of unique numbers.
- `shortToLong` — answers the **redirect** ("what long URL is `g9`?"). This is the hot path, hit on every click.
- `longToShort` — makes shortening **idempotent** ("have I seen this URL before? give back the same code").
- `encode(n)` — the private base-62 routine.

Two maps because the two questions ("code → URL" and "URL → code") are both asked, and each needs O(1). One map can't answer both directions in O(1).

## The redirect flow

```mermaid
sequenceDiagram
    participant U as User
    participant S as Shortener
    participant DB as Maps
    U->>S: GET /g9
    S->>DB: shortToLong["g9"]?
    DB-->>S: long URL (or miss)
    alt found
        S-->>U: 301 redirect to long URL
    else not found
        S-->>U: 404
    end
```

**Reading the diagram.** A click on the short link is just a map lookup: strip the domain to get the code, look it up in `shortToLong`, and either issue an HTTP **301/302 redirect** to the long URL or return **404** if unknown. The redirect is the most frequent operation by far — billions per day — which is why it must be O(1) and heavily cached.

### Patterns angle

| Requirement | Pattern |
|-------------|---------|
| "Switch ID generation (counter vs hash vs snowflake)" | **Strategy** |
| "Cache hot redirects in front of the DB" | **Proxy / Decorator** (caching layer) |
| "Track click analytics on each expand" | **Observer** |
| "Build shorteners with different configs" | **Factory / Builder** |

---

# LEVEL 3 — Advanced: a runnable implementation

```cpp
#include <iostream>
#include <string>
#include <unordered_map>

class UrlShortener {
    const std::string BASE =
        "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"; // 62 chars
    const std::string domain = "https://sho.rt/";
    long counter = 1000;                          // starting id
    std::unordered_map<std::string, std::string> shortToLong;  // redirect path
    std::unordered_map<std::string, std::string> longToShort;  // idempotency

    std::string encode(long n) {                  // base-62 of a number
        if (n == 0) return "0";
        std::string s;
        while (n > 0) { s += BASE[n % 62]; n /= 62; }
        return std::string(s.rbegin(), s.rend()); // reverse to big-endian
    }
public:
    std::string shorten(const std::string& url) {
        auto it = longToShort.find(url);
        if (it != longToShort.end()) {            // idempotent
            std::cout << "shorten(" << url << ") -> " << it->second << " [cached]\n";
            return it->second;
        }
        std::string code = encode(++counter);
        std::string shortUrl = domain + code;
        shortToLong[code] = url;
        longToShort[url] = shortUrl;
        std::cout << "shorten(" << url << ") -> " << shortUrl << "\n";
        return shortUrl;
    }

    std::string expand(const std::string& shortUrl) {
        std::string code = shortUrl.substr(domain.size());
        auto it = shortToLong.find(code);
        if (it == shortToLong.end()) {
            std::cout << "expand(" << shortUrl << ") -> NOT FOUND\n";
            return "";
        }
        std::cout << "expand(" << shortUrl << ") -> " << it->second << "\n";
        return it->second;
    }

    bool shortenCustom(const std::string& url, const std::string& alias) {
        if (shortToLong.count(alias)) {           // collision check for custom codes
            std::cout << "custom alias \"" << alias << "\" already taken\n";
            return false;
        }
        shortToLong[alias] = url;
        longToShort[url] = domain + alias;
        std::cout << "custom: " << domain + alias << " -> " << url << "\n";
        return true;
    }
};

int main() {
    UrlShortener s;
    auto a = s.shorten("https://example.com/very/long/path?q=1");  // id 1001 -> g9
    auto b = s.shorten("https://openai.com/research");             // id 1002 -> ga
    s.shorten("https://example.com/very/long/path?q=1");           // duplicate -> cached

    s.expand(a);
    s.expand(b);
    s.expand("https://sho.rt/zzzz");                               // not found

    s.shortenCustom("https://my.site/promo", "summer");
    s.shortenCustom("https://other.site", "summer");               // collision
    s.expand("https://sho.rt/summer");
}
```

**Output:**

```
shorten(https://example.com/very/long/path?q=1) -> https://sho.rt/g9
shorten(https://openai.com/research) -> https://sho.rt/ga
shorten(https://example.com/very/long/path?q=1) -> https://sho.rt/g9 [cached]
expand(https://sho.rt/g9) -> https://example.com/very/long/path?q=1
expand(https://sho.rt/ga) -> https://openai.com/research
expand(https://sho.rt/zzzz) -> NOT FOUND
custom: https://sho.rt/summer -> https://my.site/promo
custom alias "summer" already taken
expand(https://sho.rt/summer) -> https://my.site/promo
```

### Dry run — how `g9` is born

1. `counter` starts at 1000. First `shorten` → `++counter = 1001`.
2. `encode(1001)`: `1001 % 62 = 9` → `'9'`, `1001 / 62 = 16`; `16 % 62 = 16` → `'g'`, `16 / 62 = 0`. Collected `"9g"`, reversed → **`"g9"`**. Short URL = `https://sho.rt/g9`.
3. Second `shorten` → `1002` → `1002%62=10`→`'a'`, `1002/62=16`→`'g'` → reversed `"ga"`.
4. Third `shorten` of the *first* URL: found in `longToShort` → returns the same `g9` (**idempotent**), no new code.
5. `expand` strips `https://sho.rt/` and looks up the code; `zzzz` isn't in the map → NOT FOUND.
6. Custom alias `summer` succeeds the first time; the second attempt collides (already a key) → rejected. `expand` of `/summer` resolves to the first URL.

### Scaling notes (real bit.ly)

- **Reads ≫ writes.** Clicks (expand) vastly outnumber creates. Put a **cache** (Redis/LRU — see chapter 13) in front of `shortToLong`; most redirects never touch the DB.
- **Distributed unique ids.** A single counter is a bottleneck and a single point of failure. Use **ranges/tickets** (each app server grabs a block of ids), **Snowflake ids**, or a key-generation service. Make id generation a **Strategy**.
- **301 vs 302.** `301` (permanent) lets browsers/CDNs cache the redirect (fewer hits, but you lose per-click analytics); `302` (temporary) keeps every click flowing through you for tracking. Pick deliberately.
- **Analytics.** Each expand emits a click event (**Observer**) to a stream for counting, geo, referrer.
- **Expiry & abuse.** TTLs for temporary links; scan/blocklist for malware/phishing targets.

---

# How this satisfies SOLID

- **S — Single Responsibility.** The class maps URLs ↔ codes; encoding is a private helper; analytics/caching are separate concerns.
- **O — Open/Closed.** Make id generation a `IdStrategy` and add Snowflake/hash without touching shorten/expand.
- **L — Liskov.** Any `IdStrategy` substitutes cleanly behind the same interface.
- **I — Interface Segregation.** The public surface is just `shorten`, `expand`, `shortenCustom`.
- **D — Dependency Inversion.** Callers depend on those methods, not on the map/encoding internals.

---

# Interview Q&A bank

**Q1. How do you generate short codes without collisions?**
Assign each URL a unique number (counter) and base-62 encode it. Unique number ⇒ unique code, no retry needed.

**Q2. Counter vs hashing the URL — trade-offs?**
Counter: collision-free, but predictable/sequential (leaks volume). Hash: stateless and even-looking, but truncation collides so you must check-and-retry.

**Q3. Why two hash maps?**
`shortToLong` powers the redirect; `longToShort` makes re-shortening idempotent. Each direction needs O(1).

**Q4. How short can codes be?**
Base-62 with 6 chars = 62⁶ ≈ 57 billion combinations — plenty for a long time.

**Q5. The single counter is a bottleneck — fix it?**
Hand out id **ranges** to each server (ticket server), or use Snowflake-style ids embedding machine + time. Wrap as a Strategy.

**Q6. 301 or 302 redirect?**
301 is cacheable (faster, fewer hits) but hides clicks; 302 routes every click through you for analytics. Choose by whether you need tracking.

**Q7. How do you handle custom aliases?**
They share the code namespace, so you must **check for collisions** before accepting (unlike generated codes, which are unique by construction).

---

# Pitfalls & curveballs

- **Forgetting to reverse in base-62.** Building the string from the least-significant digit gives a reversed code — remember the final reverse.
- **Not making shorten idempotent.** Without `longToShort`, the same URL gets a new code every call, wasting the id space.
- **Collision-checking generated codes.** Counter codes are unique by construction — only *custom* aliases need a collision check.
- **Single global counter in prod.** It's a bottleneck and SPOF; use id ranges or distributed ids.
- **301 when you wanted analytics.** A cached permanent redirect means clicks stop reaching you.

---

# Exercises

**Beginner**
1. Add a `stats()` that prints how many URLs are stored.
2. Reject invalid short URLs (wrong domain prefix) in `expand`.

**Intermediate**
3. Extract id generation into an `IdStrategy` and add a **random base-62** generator with collision-retry.
4. Add **click counting**: each `expand` increments a per-code counter (Observer-style).

**Advanced**
5. Add an **LRU cache** (chapter 13) in front of `shortToLong` and show hits skipping the map.
6. Simulate a **ticket server**: two `UrlShortener` nodes draw ids from disjoint ranges so codes never collide.

---

# 📚 References / further reading
- *System Design Interview* (Alex Xu) — the URL shortener chapter (base-62, ranges, caching).
- Instagram engineering — Sharding & ID generation (Snowflake-style ids).
- *Design Patterns* (GoF) — Strategy (id generation), Proxy (caching), Observer (analytics).

---

# ✅ Takeaways
- **Unique number → base-62 → short code.** Uniqueness of the number guarantees uniqueness of the code.
- Keep **two maps**: `code→URL` (redirect) and `URL→code` (idempotency).
- Only **custom aliases** need collision checks; generated codes don't.
- At scale it's all about **read caching, distributed id generation, and 301-vs-302** — not the class.

➡ Next: [Uber / Ride-Hailing](./15_Uber_Ride_Hailing.md)
