# 🐦 Design Twitter / X (news feed & fan-out)

> **Goal:** model users who **follow** each other, **post** tweets, **like** them, and see a **timeline** assembled from the people they follow — with a pluggable ranking rule (newest-first vs most-liked).

"Design Twitter" is really "design a news feed." The whole interview hinges on one question: **when alice tweets, how does it reach her followers' timelines?** The answer (fan-out on write vs fan-out on read) is the crux, and it maps cleanly onto the **Observer** pattern.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Tweet** | A short post: author, text, like-count, timestamp. |
| **Follow** | A *one-directional* edge: carol follows alice ⇒ carol sees alice's tweets (not vice-versa). |
| **Follower** | Someone who receives your tweets. |
| **Timeline / Feed** | The list of tweets a user sees, assembled from people they follow. |
| **Fan-out on write** | When you tweet, *push* a copy into every follower's timeline immediately. |
| **Fan-out on read** | When you open the app, *pull* recent tweets from everyone you follow and merge. |
| **Ranking** | The rule that orders the feed (chronological, most-liked, ML-scored…). |

The one sentence to remember: **following is a directed graph, and a timeline is that graph's edges collapsed into a sorted list.**

---

# LEVEL 1 — Beginner: nouns, verbs, and the follow graph

Read the prompt and extract:

- Nouns → `User`, `Tweet`, `Timeline`.
- Verbs → `follow`, `post`, `like`, `showFeed`.

The single most important structure is the **follow graph**:

```mermaid
flowchart LR
    bob -->|follows| alice
    carol -->|follows| alice
    carol -->|follows| bob
```

**Reading the diagram.** An arrow `X --> Y` means "*X follows Y*", so tweets flow *backwards* along the arrow: alice's tweet travels to bob and carol; bob's tweet travels to carol. Alice follows no one, so her own feed only contains her own tweets. Notice the relationship is **directional** — alice does *not* automatically see carol's tweets. Getting this direction right is half the battle.

So the simplest mental model of posting:

```mermaid
flowchart LR
    A[alice.post] --> B{who follows alice?}
    B --> C[push to bob's timeline]
    B --> D[push to carol's timeline]
```

**Reading the diagram.** Posting is a *broadcast*: look up alice's follower list, then drop the new tweet into each one's timeline. That broadcast is exactly the **Observer** pattern — the followers are observers subscribed to the author.

---

# LEVEL 2 — Intermediate: relationships, patterns, fan-out trade-off

## Class relationships

```mermaid
classDiagram
    class User {
      +follow(target)
      +post(text) Tweet
      +like(t)
      +showFeed(strategy)
      +onTweet(t)
    }
    class Tweet { +int id; +string author; +string text; +int likes; +int time }
    class Follower { <<interface>> +onTweet(t) }
    class FeedStrategy { <<interface>> +rank(tweets) }
    class Chronological
    class MostLiked

    Follower <|.. User
    User o--> Tweet : owns/timeline
    User --> User : follows
    User ..> FeedStrategy : ranks with
    FeedStrategy <|.. Chronological
    FeedStrategy <|.. MostLiked
```

**Reading the diagram.** Legend: `<|..` implements, `o-->` owns, `-->` association, `..>` transient use.

- `Follower <|.. User`: a `User` **is a** `Follower` — it implements `onTweet`, the callback that fires when someone they follow posts. That's the Observer hook.
- `User --> User : follows`: users **refer to** other users (the follow graph). It's an association, not ownership — you don't *own* the people you follow.
- `User o--> Tweet`: a user **owns** its tweets and holds a timeline of tweet pointers.
- `User ..> FeedStrategy`: ranking is **handed in** at view-time (`showFeed(strategy)`) — the user isn't permanently bound to one ranking.

## Fan-out on write vs fan-out on read

This is *the* interview discussion.

```mermaid
flowchart TD
    subgraph Write[Fan-out on WRITE]
        W1[alice tweets] --> W2[copy into every follower's timeline NOW]
        W2 --> W3[read = O(1): timeline already built]
    end
    subgraph Read[Fan-out on READ]
        R1[alice tweets] --> R2[store once in alice's tweet list]
        R3[carol opens app] --> R4[pull from everyone carol follows + merge]
    end
```

**Reading the diagram.** Two strategies, opposite costs:

- **Fan-out on write** (top): posting is expensive (touch N follower timelines), but reading is instant. Great for normal users.
- **Fan-out on read** (bottom): posting is cheap (store once), but reading is expensive (gather + merge at view-time). Great for **celebrities** with 100M followers — you can't push to 100M inboxes per tweet.
- Real Twitter uses a **hybrid**: fan-out on write for most users, fan-out on read for celebrities, merged at read-time.

Our code below implements **fan-out on write** because it's the clearest illustration of Observer. The `post()` method loops over followers and calls `onTweet`.

| Requirement | Pattern |
|-------------|---------|
| "When I tweet, followers' feeds update" | **Observer** |
| "Order the feed by time / likes / ML score" | **Strategy** |
| "Different tweet kinds (text, retweet, reply)" | **Composite / Decorator** (extension) |
| "Build tweets/notifications uniformly" | **Factory** (optional) |

---

# LEVEL 3 — Advanced: a runnable implementation

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <algorithm>

struct Tweet {
    int id;
    std::string author;
    std::string text;
    int likes = 0;
    int time;   // logical timestamp (higher = newer)
};

// ---------- Feed ranking strategy ----------
struct FeedStrategy {
    virtual std::vector<Tweet*> rank(std::vector<Tweet*> in) = 0;
    virtual std::string name() const = 0;
    virtual ~FeedStrategy() = default;
};
struct Chronological : FeedStrategy {
    std::vector<Tweet*> rank(std::vector<Tweet*> in) override {
        std::sort(in.begin(), in.end(), [](Tweet* a, Tweet* b){ return a->time > b->time; });
        return in;
    }
    std::string name() const override { return "Chronological"; }
};
struct MostLiked : FeedStrategy {
    std::vector<Tweet*> rank(std::vector<Tweet*> in) override {
        std::sort(in.begin(), in.end(), [](Tweet* a, Tweet* b){
            if (a->likes != b->likes) return a->likes > b->likes;
            return a->time > b->time;          // tie-break: newer first
        });
        return in;
    }
    std::string name() const override { return "MostLiked"; }
};

class User;

// ---------- Follower observer ----------
struct Follower {
    virtual void onTweet(Tweet* t) = 0;
    virtual ~Follower() = default;
};

class User : public Follower {
    std::string name_;
    std::vector<User*> followers;       // who gets my tweets
    std::vector<Tweet*> timeline;       // tweets pushed to me (incl. my own)
    std::vector<std::unique_ptr<Tweet>> myTweets;
    static int seq;                     // global tweet id
    static int clock;                   // global logical time
public:
    explicit User(std::string n): name_(std::move(n)) {}
    const std::string& name() const { return name_; }

    void follow(User& target) { target.followers.push_back(this); }   // I subscribe to target

    Tweet* post(const std::string& text) {
        auto t = std::make_unique<Tweet>(Tweet{++seq, name_, text, 0, ++clock});
        Tweet* ref = t.get();
        myTweets.push_back(std::move(t));
        timeline.push_back(ref);                       // I see my own tweet
        std::cout << name_ << " tweeted: \"" << text << "\" (#" << ref->id << ")\n";
        for (auto* f : followers) f->onTweet(ref);     // FAN-OUT ON WRITE
        return ref;
    }

    void onTweet(Tweet* t) override { timeline.push_back(t); }   // Observer callback

    void like(Tweet* t) { t->likes++; std::cout << name_ << " liked #" << t->id << "\n"; }

    void showFeed(FeedStrategy& strat) {
        std::cout << "-- " << name_ << "'s feed (" << strat.name() << ") --\n";
        for (Tweet* t : strat.rank(timeline))
            std::cout << "   #" << t->id << " @" << t->author
                      << ": " << t->text << "  [" << t->likes << " likes]\n";
    }
};
int User::seq = 0;
int User::clock = 0;

int main() {
    User alice("alice"), bob("bob"), carol("carol");

    // Follow graph: bob->alice, carol->alice, carol->bob
    bob.follow(alice);
    carol.follow(alice);
    carol.follow(bob);

    Tweet* t1 = alice.post("hello world");
    Tweet* t2 = bob.post("LLD is fun");
    Tweet* t3 = alice.post("design patterns FTW");

    carol.like(t1);
    carol.like(t3);
    bob.like(t3);

    std::cout << "\n";
    Chronological chrono;
    MostLiked liked;
    carol.showFeed(chrono);     // carol follows alice + bob -> sees t1, t2, t3
    std::cout << "\n";
    carol.showFeed(liked);
}
```

**Output:**

```
alice tweeted: "hello world" (#1)
bob tweeted: "LLD is fun" (#2)
alice tweeted: "design patterns FTW" (#3)
carol liked #1
carol liked #3
bob liked #3

-- carol's feed (Chronological) --
   #3 @alice: design patterns FTW  [2 likes]
   #2 @bob: LLD is fun  [0 likes]
   #1 @alice: hello world  [1 likes]

-- carol's feed (MostLiked) --
   #3 @alice: design patterns FTW  [2 likes]
   #1 @alice: hello world  [1 likes]
   #2 @bob: LLD is fun  [0 likes]
```

### Dry run — follow the fan-out

1. Follow edges registered: alice's followers = {bob, carol}; bob's followers = {carol}.
2. `alice.post("hello world")` → tweet #1 (time 1). Pushed to alice's own timeline **and** to bob and carol (fan-out on write).
3. `bob.post("LLD is fun")` → tweet #2 (time 2). Pushed to bob and to carol.
4. `alice.post("design patterns FTW")` → tweet #3 (time 3). Pushed to bob and carol.
5. carol's timeline now = `[#1, #2, #3]` (she follows both alice and bob).
6. Likes: #1→1, #3→2 (carol + bob).
7. **Chronological** sorts by `time` desc → #3, #2, #1.
8. **MostLiked** sorts by `likes` desc, newer breaks ties → #3 (2 likes), #1 (1 like), #2 (0 likes). Same tweets, *different order* — that's Strategy doing its job without touching `User`.

### Scaling notes (real Twitter)

- **Celebrity problem.** Fan-out on write to 100M followers per tweet is impossible. Switch celebrities to **fan-out on read** and merge at view-time → the hybrid model.
- **Timeline storage.** Each user's timeline is a capped list (e.g. last 800 tweets) in a fast store (Redis), not recomputed from scratch.
- **Ranking at scale.** `MostLiked` becomes an ML model scoring recency, affinity, and engagement — still a `FeedStrategy`, just a heavier one.
- **Pagination.** Feeds are infinite-scroll; return a cursor, not the whole list.

---

# How this satisfies SOLID

- **S — Single Responsibility.** `Tweet` is data, `User` manages graph + timeline, each `FeedStrategy` owns one ordering rule.
- **O — Open/Closed.** Add `MLRanked` ranking as a new strategy; `User.showFeed` never changes.
- **L — Liskov.** Any `FeedStrategy` plugs into `showFeed`; any `Follower` receives `onTweet`.
- **I — Interface Segregation.** `Follower` (one method) and `FeedStrategy` (one method) are tiny, focused contracts.
- **D — Dependency Inversion.** `User` posts to the `Follower` abstraction, not to concrete users; it ranks via the `FeedStrategy` abstraction.

---

# Interview Q&A bank

**Q1. Fan-out on write vs read — when do you use each?**
Write for normal users (cheap reads, feeds pre-built); read for celebrities (cheap writes, merge at view-time). Real systems use a hybrid.

**Q2. Which pattern delivers tweets to followers?**
Observer. Followers subscribe by following; `post()` notifies each via `onTweet`.

**Q3. How do you support different feed orderings?**
Strategy. `Chronological`, `MostLiked`, `MLRanked` are interchangeable `FeedStrategy` objects passed to `showFeed`.

**Q4. Is following symmetric?**
No — it's a *directed* edge. `carol.follow(alice)` does not make alice see carol. That's why `follow` only touches `target.followers`.

**Q5. How would you cap memory for timelines?**
Store only the most recent K tweets per timeline; older ones are fetched on demand (fan-out on read for the tail).

**Q6. How do retweets/replies fit?**
Model them as tweet subtypes or a Composite (a retweet *wraps* another tweet). The timeline still holds `Tweet*`.

**Q7. Two people like the same tweet at once — race condition?**
`likes++` isn't atomic. Use an atomic counter or a DB increment; at scale, likes are often counted approximately and reconciled.

---

# Pitfalls & curveballs

- **Wrong follow direction.** Pushing tweets to *who you follow* instead of *your followers* is the classic bug. Tweets flow to `followers`.
- **Recomputing the feed from the whole graph on every read.** That's O(following × tweets) per open — pre-build with fan-out on write.
- **Storing whole Tweet copies per follower.** Store *pointers/ids*, not duplicates, or memory explodes.
- **Forgetting the celebrity edge case.** An interviewer will always bring up "what if Taylor Swift tweets?" — have the hybrid answer ready.
- **Unbounded timelines.** Cap them; infinite growth kills memory.

---

# Exercises

**Beginner**
1. Add `unfollow(User&)`.
2. Add a feed that filters out tweets with 0 likes.

**Intermediate**
3. Implement `Retweet` as a tweet that references an original; show the original author in the feed.
4. Add fan-out on **read** as an alternative and let each user choose their mode.

**Advanced**
5. Implement the **hybrid** model: users with > N followers are "celebrities" handled by read-time merge; everyone else by write-time push.
6. Add cursor-based pagination to `showFeed` (return 2 tweets at a time with a "next" cursor).

---

# 📚 References / further reading
- *Designing Data-Intensive Applications* (Kleppmann) — the Twitter timeline case study (fan-out trade-offs).
- *Design Patterns* (GoF) — Observer, Strategy, Composite.
- High Scalability blog — "Twitter timeline architecture" write-ups.

---

# ✅ Takeaways
- **Following is a directed graph; a timeline is that graph collapsed into a ranked list.**
- **Observer** delivers tweets to followers; **Strategy** ranks the feed.
- **Fan-out on write** = fast reads; **fan-out on read** = cheap writes; **hybrid** = both, split by follower count.
- Tweets flow to your **followers**, not to the people you follow — get the direction right.

➡ Next: [WhatsApp / Chat system](./11_WhatsApp_Chat.md)
