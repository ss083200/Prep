# Rate Limiter — Saying "Slow Down" Without Falling Over

> **Goal:** Design a rate limiter — the component that decides *"is this request allowed right now, or has the caller asked too often?"* It's everywhere: APIs (GitHub, Stripe, Twitter), login throttling, protecting a database from a stampede. It's a favourite interview problem because it's small enough to finish, yet it touches **algorithms** (4 classic strategies, each with real trade-offs), **the Strategy pattern**, **concurrency**, and **distributed systems**. We go slow at the start (what even *is* a "rate"?), then ramp up to production concerns. Lots of diagrams, runnable C++, a full interview Q&A bank, and references you can actually go read.

---

## 📖 Tiny Glossary (read first, 60 seconds)

- **Rate limit** = a cap like *"100 requests per minute per user."* Two numbers: a **count** and a **window** (time span).
- **Throttle** = to reject or delay requests that exceed the cap.
- **Window** = the slice of time the count applies to (per second, per minute, per hour).
- **Burst** = a sudden spike of requests in a very short time. Some algorithms allow bursts, some smooth them out.
- **Token** = a "permission slip." A request must take a token to proceed; tokens refill over time.
- **`429 Too Many Requests`** = the standard HTTP status a server returns when you're rate-limited.

---

# LEVEL 1 — Beginner: why do we even need this?

## 1.1 The problem in one picture

Imagine a coffee shop with one barista. If 500 people order in the same second, the barista melts down and *everyone* waits forever — even the polite customers. A rate limiter is the bouncer at the door saying *"I'll let in 2 orders per second; the rest, please wait or come back."*

In software, without a limiter:
- One buggy or malicious client can hammer your API and **starve everyone else** (a noisy neighbour).
- Your database gets a traffic spike it can't handle → **cascading failure**.
- You can't offer fair "free vs paid" tiers (free = 100/day, paid = 100,000/day).

```
Without limiter:  ████████████████████  (1000 req/s → server dies 💀)
With limiter:     ████░░░░████░░░░████   (allow N, reject/queue the rest ✅)
```

🔑 **Remember:** *A rate limiter trades a few rejected requests now for the whole system staying alive.* Rejecting 1% politely beats crashing 100%.

## 1.2 What "allow or deny" looks like

The entire job boils down to one method:

```cpp
bool allowRequest(userId);   // true = let it through, false = reject (send 429)
```

Everything else — which algorithm, where it runs, how it scales — is *how* we answer that one question correctly and fast.

---

# LEVEL 2 — Intermediate: the four classic algorithms

There are four textbook approaches. The interviewer almost always wants you to **compare** them, so learn the trade-offs, not just the code.

### 2.1 Fixed Window Counter

Keep a counter per user that **resets every window** (e.g. every minute). Allow until the counter hits the limit.

```
minute 12:00:00–12:00:59 → count requests, cap at 100
minute 12:01:00 → counter resets to 0
```

```mermaid
flowchart LR
    R[request] --> C{count < limit<br/>in this minute?}
    C -->|yes| A[allow, count++]
    C -->|no| D[reject 429]
```
*Reading it:* the diamond is the single **decision** — is this minute's counter still under the limit? — and the two labelled branches are the only outcomes (allow + increment, or reject with HTTP 429). Notice there's nothing about *when* in the minute the request arrived; that omission is exactly the flaw called out next.

- ✅ Dead simple, tiny memory (one number per user).
- ❌ **Boundary burst problem:** a user can send 100 requests at 12:00:59 *and* 100 more at 12:01:00 — that's **200 requests in one second**, even though the limit is "100 per minute." The window edge is a loophole.

### 2.2 Sliding Window Log

Store a **timestamp for every request**. To decide, count how many timestamps fall within the last 60 seconds (a rolling window, not a fixed clock-minute).

- ✅ Perfectly accurate — no boundary bug.
- ❌ **Memory heavy:** you store every request's timestamp. A user doing 10k req/min costs 10k timestamps. Cleanup work too.

### 2.3 Sliding Window Counter (the practical favourite)

A hybrid: keep counters for the current and previous fixed windows, then **weight** the previous window by how much of it still overlaps the rolling window. Approximates the sliding log with O(1) memory.

```
allowed ≈ currentCount + previousCount × (overlap fraction of previous window)
```

- ✅ Smooths the boundary burst, tiny memory. This is what many real systems use (e.g. Cloudflare's writeup below).
- ❌ Slightly approximate (good enough in practice).

### 2.4 Token Bucket (the most popular)

A bucket holds up to **capacity** tokens. Tokens **refill at a steady rate** (e.g. 10/sec). Each request removes one token; if the bucket is empty, reject. Unused tokens accumulate up to the cap, so it **allows short bursts** while bounding the long-term average.

```mermaid
flowchart TD
    Refill[refill: +rate tokens/sec, max=capacity] --> Bucket[(token bucket)]
    Req[request] --> Take{tokens >= 1?}
    Bucket --> Take
    Take -->|yes| Allow[allow, tokens--]
    Take -->|no| Reject[reject 429]
```
*Reading it:* two independent flows meet at the decision diamond. The **top** path is the *refiller* — it steadily tops the bucket up to `capacity` over time, regardless of traffic. The **bottom** path is a *request*, which asks "is there ≥1 token?" and either spends one (allow) or is rejected. The cylinder `(token bucket)` is the shared state both flows touch. Because tokens accumulate up to the cap while traffic is quiet, a sudden cluster of requests can spend that saved-up balance — which is precisely how it permits short bursts while bounding the long-run average.

- ✅ Allows controlled bursts (nice for real users who click in clusters), O(1) memory, smooth average. Industry default (AWS, Stripe-style).
- ❌ Two parameters to tune (capacity vs refill rate).

> **Leaky Bucket** is token bucket's cousin: requests enter a queue ("bucket with a hole") and drain at a *constant* rate. It **smooths** output to a fixed pace (no bursts at all), good for traffic shaping. Token bucket allows bursts; leaky bucket forbids them — that's the key difference interviewers probe.

### 2.5 Cheat-sheet (memorize this table)

| Algorithm | Memory | Burst handling | Accuracy | Use when |
|-----------|--------|----------------|----------|----------|
| Fixed Window | O(1) | ❌ boundary bug | low | quick & dirty, low stakes |
| Sliding Log | O(requests) | ✅ exact | perfect | accuracy critical, low volume |
| Sliding Counter | O(1) | ✅ good | ~99% | **general purpose, high volume** |
| Token Bucket | O(1) | ✅ allows bursts | good | **APIs, smooth average + bursts** |
| Leaky Bucket | O(queue) | smooths to constant | good | traffic shaping, steady drain |

---

# LEVEL 3 — Advanced: design it with the Strategy pattern + runnable code

Notice all five share the **same question** (`allow?`) but **different rules**. That's a textbook [Strategy pattern](../Design%20Patterns/Behavioral/01_Strategy.md): one interface, swappable algorithms. The rest of the system never changes when you switch algorithms.

```mermaid
classDiagram
    class RateLimiter { +allow(user) }
    class Algorithm { +allow(user, now)* }
    class FixedWindow
    class TokenBucket
    class SlidingCounter
    RateLimiter o--> Algorithm : uses
    Algorithm <|-- FixedWindow
    Algorithm <|-- TokenBucket
    Algorithm <|-- SlidingCounter
```
**Reading the diagram.** Textbook **Strategy** shape. `RateLimiter o--> Algorithm : uses` means the limiter *holds one* algorithm object and calls its `allow(user, now)` through the interface only. The three `<|--` arrows say `FixedWindow`, `TokenBucket`, `SlidingCounter` are each an `Algorithm`. So the public API (`RateLimiter.allow(user)`) is frozen while the *counting policy* swaps freely underneath — switch a service from fixed-window to token-bucket by changing one object, with no caller changes. Each algorithm's very different bookkeeping (a window counter vs. a refilling bucket vs. a rolling estimate) hides entirely behind that one `allow()` method.

## 3.1 Runnable C++ (Token Bucket + Fixed Window behind one interface)

```cpp
#include <iostream>
#include <unordered_map>
#include <string>
#include <algorithm>

// "now" is passed in (seconds) so the demo is deterministic — no real sleeping.
struct Algorithm {
    virtual bool allow(const std::string& user, double now)=0;
    virtual ~Algorithm()=default;
};

// ---------- Token Bucket ----------
class TokenBucket : public Algorithm {
    double capacity, refillPerSec;
    struct Bucket { double tokens; double lastRefill; };
    std::unordered_map<std::string, Bucket> buckets;
public:
    TokenBucket(double cap, double rate):capacity(cap),refillPerSec(rate){}
    bool allow(const std::string& user, double now) override {
        auto& b = buckets.try_emplace(user, Bucket{capacity, now}).first->second;
        // refill based on elapsed time, capped at capacity
        double elapsed = now - b.lastRefill;
        b.tokens = std::min(capacity, b.tokens + elapsed * refillPerSec);
        b.lastRefill = now;
        if(b.tokens >= 1.0){ b.tokens -= 1.0; return true; }
        return false;
    }
};

// ---------- Fixed Window ----------
class FixedWindow : public Algorithm {
    int limit; double windowSec;
    struct W { long windowId; int count; };
    std::unordered_map<std::string, W> windows;
public:
    FixedWindow(int lim, double win):limit(lim),windowSec(win){}
    bool allow(const std::string& user, double now) override {
        long id = (long)(now / windowSec);
        auto& w = windows[user];
        if(w.windowId != id){ w.windowId = id; w.count = 0; }   // new window → reset
        if(w.count < limit){ w.count++; return true; }
        return false;
    }
};

// ---------- The limiter (depends on the abstraction) ----------
class RateLimiter {
    Algorithm& algo;
public:
    RateLimiter(Algorithm& a):algo(a){}
    void handle(const std::string& user, double now){
        std::cout<<"t="<<now<<" "<<user<<": "
                 <<(algo.allow(user, now) ? "ALLOW ✅" : "REJECT 429 ❌")<<"\n";
    }
};

int main(){
    std::cout<<"== Token Bucket: capacity 3, refill 1/sec ==\n";
    TokenBucket tb(3, 1);
    RateLimiter rl(tb);
    rl.handle("alice", 0.0);   // 3 tokens → allow (2 left)
    rl.handle("alice", 0.0);   // allow (1 left)
    rl.handle("alice", 0.0);   // allow (0 left)
    rl.handle("alice", 0.0);   // empty → reject
    rl.handle("alice", 2.0);   // 2s passed → +2 tokens → allow

    std::cout<<"\n== Fixed Window: 2 per 1s window ==\n";
    FixedWindow fw(2, 1.0);
    RateLimiter rl2(fw);
    rl2.handle("bob", 0.1);    // window 0 → allow (1)
    rl2.handle("bob", 0.9);    // window 0 → allow (2)
    rl2.handle("bob", 0.95);   // window 0 → reject (limit hit)
    rl2.handle("bob", 1.05);   // window 1 → reset → allow
}
```
**Output:**
```
== Token Bucket: capacity 3, refill 1/sec ==
t=0 alice: ALLOW ✅
t=0 alice: ALLOW ✅
t=0 alice: ALLOW ✅
t=0 alice: REJECT 429 ❌
t=2 alice: ALLOW ✅

== Fixed Window: 2 per 1s window ==
t=0.1 bob: ALLOW ✅
t=0.9 bob: ALLOW ✅
t=0.95 bob: REJECT 429 ❌
t=1.05 bob: ALLOW ✅
```

## 3.2 Dry run (token bucket, trace it)
```
start: alice bucket = {tokens=3, lastRefill=0}
t=0 allow: refill 0 → tokens 3 ≥1 → take → tokens 2 → ALLOW
t=0 allow: tokens 2 → take → 1 → ALLOW
t=0 allow: tokens 1 → take → 0 → ALLOW
t=0 allow: tokens 0 <1 → REJECT
t=2 allow: elapsed 2 → +2 tokens → tokens 2 (capped at 3) → take → 1 → ALLOW
```
Swap `TokenBucket` for `SlidingCounter` and **nothing in `RateLimiter` changes** — Strategy doing its job. Notice the fixed-window boundary loophole is visible too: bob could fire 2 at t=0.95 *and* 2 at t=1.05 → 4 requests in 0.1s despite "2 per second."

---

# Going distributed (the senior-level part)

A single process with a `std::unordered_map` works for one server. Real APIs run **many servers behind a load balancer**, so the counter must be **shared** — otherwise each server allows the full limit and the real limit becomes N× too high.

```mermaid
flowchart TD
    LB[Load Balancer] --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]
    S1 --> R[(Redis<br/>shared counters)]
    S2 --> R
    S3 --> R
```
**Reading the diagram.** Top-to-bottom deployment view. The `Load Balancer` fans incoming traffic across three interchangeable servers — and *that fan-out is the problem*: if each server kept its own counter, every one would allow the full limit and the true limit would be 3× too high. The fix is the **single shared box at the bottom**: all three servers point at one `Redis` store, so the counter is global no matter which server you hit. Read the converging arrows (`S1/S2/S3 --> R`) as "one source of truth"; the cylinder shape `[(...)]` denotes a datastore. Everything below about atomic `INCR` is about making those three concurrent arrows safe.

- **Where to store state:** a fast central store, typically **Redis** (atomic `INCR`+`EXPIRE`, or Lua scripts for token bucket). This is the standard answer.
- **Atomicity:** the check-and-increment must be atomic (Redis Lua / `INCR`) or two servers race — same bug family as the [BookMyShow](./04_BookMyShow.md) seat lock.
- **Latency vs accuracy trade-off:** a central store adds a network hop. Some systems use **local limiting + periodic sync** (approximate but fast).
- **Where it lives:** usually at the **API gateway** (e.g. Nginx, Envoy, Kong, AWS API Gateway) so it protects everything behind it.
- **Tell the client:** return `429` plus headers `Retry-After` and `X-RateLimit-Remaining` so well-behaved clients back off.

---

# How this satisfies SOLID
- **S** — each algorithm class does one thing (its rule); `RateLimiter` only orchestrates.
- **O** — add `LeakyBucket : Algorithm` → no edit to `RateLimiter` (Open/Closed via Strategy).
- **L** — any `Algorithm` is substitutable.
- **I** — `Algorithm` is a one-method interface (`allow`).
- **D** — `RateLimiter` depends on the `Algorithm` abstraction, not a concrete algorithm.

---

# Interview Q&A bank (rehearse these out loud)

**Q1. What's the difference between token bucket and leaky bucket?**
Token bucket *allows bursts* (saved-up tokens can be spent at once) while bounding the long-term average. Leaky bucket *forbids bursts* — requests drain at a constant rate, smoothing output. Pick token bucket for APIs (real users are bursty); leaky bucket for steady traffic shaping.

**Q2. Why is fixed window problematic?**
The boundary burst: a user can send `limit` requests at the end of one window and `limit` more at the start of the next, achieving 2× the limit in a tiny span. Sliding window counter/log fix this.

**Q3. How do you rate-limit across many servers?**
Move the counters to a shared, atomic store like Redis (`INCR`/`EXPIRE` or a Lua script). Each server checks the shared counter. Trade-off: a network hop per request; mitigate with local approximations or batching.

**Q4. Per-user, per-IP, or global?**
Usually a composite key (`user:endpoint` or `ip:route`). Per-IP catches anonymous abuse; per-user enables fair tiers; per-endpoint protects expensive routes. Often you run several limiters at once.

**Q5. What do you return when a request is limited?**
HTTP `429 Too Many Requests`, with `Retry-After` (seconds to wait) and `X-RateLimit-Limit/Remaining/Reset` headers so clients self-throttle instead of hammering.

**Q6. How much memory does each algorithm need?**
Fixed window & token bucket: O(1) per key. Sliding log: O(requests) per key. Sliding counter: O(1) per key — that's why it's the high-volume favourite.

**Q7. How do you handle clock skew / time in a distributed setting?**
Rely on the store's clock (e.g. Redis server time) rather than each app server's clock, so windows align. For token bucket, store `tokens` + `lastRefill` and refill lazily on read.

**Q8. Where should the limiter live?**
Ideally at the edge — API gateway / reverse proxy — so it shields all downstream services and rejects early (before expensive work). Application-level limiting is a second layer.

---

# Pitfalls & curveballs
- **Thread safety:** the in-memory maps above need a `mutex` (or sharded locks) under real concurrency. - **Cold start:** decide the initial token count (full bucket = generous; empty = strict). - **Fairness:** one global limit lets one user starve others — prefer per-key limits. - **Failure mode:** if Redis is down, do you *fail open* (allow all, risk overload) or *fail closed* (reject all, risk outage)? State your choice and why. - **Don't over-engineer:** for a tiny internal tool, fixed window in memory is fine.

# Exercises
1. (beg) add a `LeakyBucket` algorithm (constant drain) behind the same `Algorithm` interface. 2. (mid) make `TokenBucket` thread-safe with a `std::mutex` and test with two `std::thread`s hitting one user. 3. (adv) implement the **sliding window counter** (current + weighted previous window) and compare its decisions against fixed window at the boundary. 4. (adv) sketch (pseudocode) a Redis-backed token bucket using a Lua script for atomic refill-and-take.

# 📚 References / further reading
- *System Design Interview – An Insider's Guide* (Alex Xu), **Chapter 4: Design a Rate Limiter** — the canonical interview walkthrough.
- Cloudflare Blog — *"How we built rate limiting capable of scaling to millions of domains"* (the sliding window counter approach).
- Stripe Engineering Blog — *"Scaling your API with rate limiters"* (token bucket in production, multiple limiter types).
- Figma Engineering — *"An alternative approach to rate limiting"* (sliding window + Redis).
- Redis docs — *INCR* pattern and *rate limiting* recipes (`INCR`/`EXPIRE`, Lua scripting for atomicity).
- *Designing Data-Intensive Applications* (Martin Kleppmann) — background on distributed counters, clocks, and consistency trade-offs.
- Envoy / Nginx / Kong docs — how production gateways expose rate limiting as config.

# ✅ Takeaways
A rate limiter answers one question — `allow?` — but the *algorithm* behind it (fixed window, sliding log, sliding counter, token bucket, leaky bucket) is a classic **Strategy** swap with real memory/burst/accuracy trade-offs. Token bucket (bursts) and sliding-window counter (smooth, O(1)) are the workhorses. The senior-level twist is making it **distributed and atomic** (Redis), deciding fail-open vs fail-closed, and returning `429` + `Retry-After` so clients cooperate.

➡ Back to: [LLD Problems](./README.md)
