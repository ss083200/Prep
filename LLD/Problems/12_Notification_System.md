# 🔔 Design a Notification System

> **Goal:** deliver a message to users across multiple **channels** (email, SMS, push), let users **subscribe** to topics, swap channels without touching callers, and add cross-cutting behaviour like **retry** without rewriting any channel.

A notification system is a *pattern buffet* — it's the cleanest real-world example of four GoF patterns working together: **Strategy** (which channel), **Factory** (build a channel from a string), **Decorator** (wrap a channel with retry/logging), and **Observer** (publish a topic to its subscribers). If you can explain this design, you can explain half the GoF catalogue.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Channel** | A way to deliver: email, SMS, push, Slack… |
| **Topic** | A named stream of events users can subscribe to (`deploys`, `billing`). |
| **Subscriber** | A user + their address + preferred channel. |
| **Publish** | Send a message to *every* subscriber of a topic. |
| **Retry** | Re-attempt a failed send a few times before giving up. |
| **Decorator** | A wrapper that adds behaviour (retry, logging) around a channel, keeping the same interface. |

One sentence: **a channel is a Strategy, a Factory builds it, a Decorator wraps it, and Observer fans a topic out to subscribers.**

---

# LEVEL 1 — Beginner: one message, many ways to deliver

The naive version is a giant `if`:

```cpp
if (channel == "email") sendEmail(...);
else if (channel == "sms") sendSms(...);
else if (channel == "push") sendPush(...);
```

Every new channel edits this function — it violates Open/Closed and grows forever. The fix: make each channel a small object behind a common interface.

```mermaid
flowchart LR
    M[message] --> S{which channel?}
    S --> E[Email]
    S --> X[SMS]
    S --> P[Push]
```

**Reading the diagram.** A message needs delivering; the system picks *a* channel object and calls one method, `send(to, msg)`. Each channel knows only how to deliver itself. Adding "Slack" means writing one new class — the picker doesn't change. That interchangeable-objects-behind-one-interface idea is the **Strategy** pattern.

---

# LEVEL 2 — Intermediate: the four patterns and how they compose

## Class relationships

```mermaid
classDiagram
    class Channel { <<interface>> +send(to, msg) bool }
    class EmailChannel
    class SmsChannel
    class PushChannel
    class RetryChannel
    class ChannelFactory { +create(kind) Channel }
    class NotificationService { +subscribe(topic, sub); +publish(topic, msg) }

    Channel <|.. EmailChannel
    Channel <|.. SmsChannel
    Channel <|.. PushChannel
    Channel <|.. RetryChannel
    RetryChannel o--> Channel : wraps
    ChannelFactory ..> Channel : creates
    NotificationService ..> ChannelFactory : builds via
    NotificationService o--> Channel : sends through
```

**Reading the diagram.** Legend: `<|..` implements, `o-->` owns/wraps, `..>` creates/uses.

- The three concrete channels and `RetryChannel` **all implement** `Channel`. That's the key: a decorator *is* a channel.
- `RetryChannel o--> Channel`: it **wraps** another `Channel` and forwards to it — that's the **Decorator** relationship. Because it implements the same interface, callers can't tell a plain channel from a retried one.
- `ChannelFactory ..> Channel`: the **Factory** turns a string (`"sms"`) into the right object, so callers never `new` a concrete class.
- `NotificationService` holds topics → subscribers and, on `publish`, builds each subscriber's channel and sends. The subscribe/publish split is **Observer**.

## How a decorator stacks (Retry around SMS)

```mermaid
flowchart LR
    Caller -->|send| R[RetryChannel]
    R -->|attempt 1..n| S[SmsChannel]
    S -->|true/false| R
    R -->|final result| Caller
```

**Reading the diagram.** The caller thinks it's talking to a `Channel`. It's actually a `RetryChannel` that, on each call, loops and delegates to the *inner* `SmsChannel`. If the inner send returns false, the wrapper tries again; after N failures it gives up. You could wrap *that* in a `LoggingChannel` and the caller still wouldn't change — decorators stack because every layer shares the `Channel` interface.

| Requirement | Pattern |
|-------------|---------|
| "Support email/SMS/push interchangeably" | **Strategy** |
| "Build a channel from config/string" | **Factory** |
| "Add retry/logging without editing channels" | **Decorator** |
| "Users subscribe to topics; publish fans out" | **Observer** |
| "Try push, then SMS, then email until one works" | **Chain of Responsibility** (extension) |

---

# LEVEL 3 — Advanced: a runnable implementation

This program subscribes three users (each preferring a different channel) to a `deploys` topic, publishes one event (fans out to all three), then demonstrates the **Retry decorator** over a deliberately-flaky SMS channel (fails 3× and gives up) and over a healthy push channel (succeeds on attempt 1).

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <unordered_map>

// ---------- Channel strategy ----------
struct Channel {
    virtual bool send(const std::string& to, const std::string& msg) = 0;
    virtual std::string name() const = 0;
    virtual ~Channel() = default;
};
struct EmailChannel : Channel {
    bool send(const std::string& to, const std::string& msg) override {
        std::cout << "  [email] to " << to << ": " << msg << "\n"; return true;
    }
    std::string name() const override { return "Email"; }
};
struct SmsChannel : Channel {
    bool ok;
    explicit SmsChannel(bool succeed = true): ok(succeed) {}
    bool send(const std::string& to, const std::string& msg) override {
        std::cout << "  [sms] to " << to << ": " << msg
                  << (ok ? " (ok)" : " (FAILED)") << "\n";
        return ok;
    }
    std::string name() const override { return "SMS"; }
};
struct PushChannel : Channel {
    bool send(const std::string& to, const std::string& msg) override {
        std::cout << "  [push] to " << to << ": " << msg << "\n"; return true;
    }
    std::string name() const override { return "Push"; }
};

// ---------- Factory: string -> channel object ----------
struct ChannelFactory {
    static std::unique_ptr<Channel> create(const std::string& kind) {
        if (kind == "email") return std::make_unique<EmailChannel>();
        if (kind == "sms")   return std::make_unique<SmsChannel>();
        if (kind == "push")  return std::make_unique<PushChannel>();
        return nullptr;
    }
};

// ---------- Decorator: retry around any channel ----------
struct RetryChannel : Channel {
    std::unique_ptr<Channel> inner;
    int attempts;
    RetryChannel(std::unique_ptr<Channel> c, int a): inner(std::move(c)), attempts(a) {}
    bool send(const std::string& to, const std::string& msg) override {
        for (int i = 1; i <= attempts; ++i) {
            std::cout << "  (attempt " << i << "/" << attempts << ")\n";
            if (inner->send(to, msg)) return true;
        }
        std::cout << "  giving up on " << inner->name() << "\n";
        return false;
    }
    std::string name() const override { return "Retry(" + inner->name() + ")"; }
};

// ---------- Observer: topic subscribers ----------
struct Subscriber {
    std::string user;
    std::string address;
    std::string channelKind;   // preferred channel
};

class NotificationService {
    std::unordered_map<std::string, std::vector<Subscriber>> topics;
public:
    void subscribe(const std::string& topic, Subscriber s) {
        topics[topic].push_back(std::move(s));
    }
    void publish(const std::string& topic, const std::string& message) {
        std::cout << "Publishing to topic \"" << topic << "\": " << message << "\n";
        for (auto& s : topics[topic]) {
            auto ch = ChannelFactory::create(s.channelKind);   // Factory
            if (ch) ch->send(s.address, message);              // Strategy
        }
    }
};

int main() {
    NotificationService svc;
    svc.subscribe("deploys", {"alice", "alice@corp.com", "email"});
    svc.subscribe("deploys", {"bob",   "+1555",          "sms"});
    svc.subscribe("deploys", {"carol", "device-xyz",     "push"});

    svc.publish("deploys", "build #42 deployed to prod");   // Observer fan-out

    std::cout << "\nDirect send with retry over a flaky SMS channel:\n";
    RetryChannel retrySms(std::make_unique<SmsChannel>(false), 3);   // Decorator
    retrySms.send("+1999", "your OTP is 123456");

    std::cout << "\nRetry that succeeds on a healthy channel:\n";
    RetryChannel retryPush(std::make_unique<PushChannel>(), 3);
    retryPush.send("device-abc", "welcome!");
}
```

**Output:**

```
Publishing to topic "deploys": build #42 deployed to prod
  [email] to alice@corp.com: build #42 deployed to prod
  [sms] to +1555: build #42 deployed to prod (ok)
  [push] to device-xyz: build #42 deployed to prod

Direct send with retry over a flaky SMS channel:
  (attempt 1/3)
  [sms] to +1999: your OTP is 123456 (FAILED)
  (attempt 2/3)
  [sms] to +1999: your OTP is 123456 (FAILED)
  (attempt 3/3)
  [sms] to +1999: your OTP is 123456 (FAILED)
  giving up on SMS

Retry that succeeds on a healthy channel:
  (attempt 1/3)
  [push] to device-abc: welcome!
```

### Dry run — watch the four patterns fire

1. Three subscribers registered under topic `deploys`, each with a different preferred channel.
2. `publish("deploys", …)` loops subscribers. For each, the **Factory** turns the stored kind (`"email"`/`"sms"`/`"push"`) into a channel object, then the **Strategy** call `ch->send(...)` delivers. One publish → three channels, zero `if`-chains at the call site.
3. Retry over flaky SMS: `RetryChannel` (a **Decorator**) calls the inner `SmsChannel(false)` three times; each returns false; after attempt 3 it prints "giving up". The caller only ever called `send` once.
4. Retry over healthy push: attempt 1 succeeds, so it stops immediately — same wrapper, different inner channel, no caller change.

### Scaling notes (production)

- **Async via a queue.** Don't send inline. `publish` writes to a message queue (Kafka/SQS); workers consume and deliver. This decouples spikes and enables retries with backoff.
- **Idempotency & dedupe.** Network retries can double-send; attach a notification id and dedupe at the channel.
- **User preferences & quiet hours.** Per-user rules ("no SMS at 2am") become a `Strategy` consulted before send.
- **Rate limiting & batching.** Don't email someone 50 times in a minute — coalesce. (See the Rate Limiter chapter.)
- **Fallback chains.** "Try push, then SMS, then email" is **Chain of Responsibility** — each channel either handles or passes to the next.

---

# How this satisfies SOLID

- **S — Single Responsibility.** Each channel delivers one way; the factory builds; the service routes; the decorator retries. One job each.
- **O — Open/Closed.** Add `SlackChannel` or `LoggingChannel` (decorator) without editing existing code.
- **L — Liskov.** A `RetryChannel` is substitutable anywhere a `Channel` is expected — that's *why* decorators work.
- **I — Interface Segregation.** `Channel` is a single-method contract; nothing implements methods it doesn't need.
- **D — Dependency Inversion.** `NotificationService` depends on the `Channel` abstraction and the factory, never on concrete channels.

---

# Interview Q&A bank

**Q1. Name the patterns in this design and what each does.**
Strategy (interchangeable channels), Factory (string → channel), Decorator (retry/logging wrapper), Observer (topic → subscribers). Optionally Chain of Responsibility for fallback.

**Q2. Why is `RetryChannel` a `Channel` itself?**
So it's a drop-in replacement (Liskov). Callers and other decorators treat it identically, which lets decorators stack.

**Q3. How do you add a brand-new channel?**
Write one class implementing `Channel` and add one line to the factory. No existing code changes (Open/Closed).

**Q4. How would you implement "try push, else SMS, else email"?**
Chain of Responsibility: each channel attempts delivery and, on failure, delegates to the next in the chain.

**Q5. Why send through a queue instead of inline?**
Decouples traffic spikes, survives downstream outages, and enables retry-with-backoff without blocking the publisher.

**Q6. How do you avoid spamming a user?**
Rate-limit/coalesce per user (token bucket), honour quiet-hours and per-user channel preferences as a pre-send Strategy.

**Q7. How do you guarantee you don't double-send on retry?**
Idempotency: each notification has a unique id; the channel/provider dedupes on it.

---

# Pitfalls & curveballs

- **The growing `if`-chain.** The whole point is to delete it. Channels are objects, selected by Factory.
- **Decorator breaking the interface.** A decorator must implement `Channel` faithfully — same signature, same contract — or it can't substitute.
- **Sending synchronously in the request path.** A slow SMS provider shouldn't block your API. Queue it.
- **Infinite retries.** Always cap attempts and use backoff, or a dead provider stalls everything.
- **Ignoring user preferences.** Blasting every channel annoys users and burns money; respect opt-outs and quiet hours.

---

# Exercises

**Beginner**
1. Add a `SlackChannel` and wire it into the factory.
2. Add an `unsubscribe(topic, user)`.

**Intermediate**
3. Add a `LoggingChannel` decorator that prints timing around any channel, and stack it with `RetryChannel`.
4. Add per-subscriber **fallback**: try the preferred channel, then a backup (Chain of Responsibility).

**Advanced**
5. Make `publish` enqueue jobs and have a worker loop deliver them (simulate async).
6. Add a token-bucket rate limiter per user so no user gets more than K notifications per minute.

---

# 📚 References / further reading
- *Design Patterns* (GoF) — Strategy, Factory Method, Decorator, Observer, Chain of Responsibility.
- *Head First Design Patterns* — the Decorator (Starbuzz) and Observer (weather) chapters.
- AWS SNS / Twilio docs — real channel/topic/subscription models.

---

# ✅ Takeaways
- A notification system is the **four-pattern poster child**: Strategy + Factory + Decorator + Observer.
- A decorator (`RetryChannel`) **is** a `Channel`, which is why retry/logging stack without touching callers.
- Adding a channel = **one class + one factory line** (Open/Closed).
- At scale the hard parts are **async delivery, idempotency, rate-limiting, and user preferences** — not the class diagram.

➡ Next: [LRU Cache](./13_LRU_Cache.md)
