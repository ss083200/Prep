# YouTube — Designing a Video Platform from Scratch

> **Goal:** Design the object model behind a video-sharing platform (YouTube / Vimeo style). It's a fantastic interview problem because one word — "YouTube" — secretly contains **five** sub-systems: **uploading & transcoding** (one file → many resolutions), **a channel/subscription graph**, **a subscription feed** (who sees a new video), **playback** (play/pause/quality switching), and **engagement** (likes, comments, views). We start in plain English (what *is* a video, really?), build the entities, then ramp into runnable C++ with a real upload→notify→watch trace. Diagrams, SOLID mapping, an interview Q&A bank, and references throughout.

---

## 📖 Tiny Glossary (read first, 60 seconds)

- **Video** = the *logical* content (title, owner, description) — **not** the raw bytes.
- **Rendition / variant** = the same video encoded at one resolution+bitrate (144p, 360p, 720p, 1080p). One video has *many* renditions.
- **Transcoding** = converting the uploaded master file into all those renditions. Slow, runs in the background.
- **Channel** = a creator's "page"; videos belong to a channel, users **subscribe** to channels.
- **Feed / subscription box** = the list of new videos from channels you follow.
- **Fan-out** = pushing one new video into the feeds of (potentially millions of) subscribers.
- **Adaptive bitrate (ABR)** = the player switches rendition on the fly based on your network speed.

---

# LEVEL 1 — Beginner: what are we even modeling?

## 1.1 The naive mental model (and why it's wrong)

A beginner says: *"A video is an MP4 file. A user uploads it, others click play."* That's the **user's** view, not the **system's** view. The moment you try to support "watch in 360p on mobile, 1080p on wifi," the single-file idea collapses. The first real insight:

> **A `Video` is metadata + a *set of renditions*, not one file.** The bytes are stored separately (object storage / CDN); the `Video` object just *points* at them.

## 1.2 Pull the nouns out (entities)

Read the requirements like a detective and underline the nouns:

> *A **user** owns a **channel**. They **upload** a **video**, which the system **transcodes** into several **renditions**. Other users **subscribe** to the channel and get a **notification**. They **watch** the video (creating a **view**), and can **like** or **comment**.*

Nouns → candidate classes: `User`, `Channel`, `Video`, `Rendition`, `View`, `Comment`, `Subscription`, `Notification`. That's your starting class list — step 2 of the recipe.

## 1.3 The one-paragraph happy path

```
Creator uploads master.mp4
   → system creates Video{status = PROCESSING}
   → transcoder produces 360p, 720p, 1080p renditions
   → Video.status = READY
   → every subscriber's feed gets the new video  (fan-out)
   → a viewer hits play → player picks a rendition for their bandwidth → view recorded
```

🔑 **Remember:** the *interesting* engineering is the arrows, not the boxes — **transcoding** (one→many) and **fan-out** (one→many) are where the design earns its keep.

---

# LEVEL 2 — Intermediate: relationships, states, and patterns

## 2.1 Relationships (HAS-A vs IS-A)

- A `Channel` **HAS-MANY** `Video` (composition — videos die with the channel).
- A `Video` **HAS-MANY** `Rendition` (composition).
- A `User` **HAS-MANY** `Subscription`; a `Subscription` links a `User` → `Channel`.
- A `Comment` **belongs to** a `Video` and **HAS-MANY** replies (a tree → think [Composite](../Design%20Patterns/Structural/04_Composite.md)).

## 2.2 A video is a little state machine

```mermaid
stateDiagram-v2
    [*] --> Uploading
    Uploading --> Processing : bytes received
    Processing --> Ready : all renditions done
    Processing --> Failed : transcode error
    Ready --> Blocked : copyright / policy
    Blocked --> Ready : appeal upheld
    Ready --> [*]
```
**Reading the diagram.** Rounded nodes are the states a single video can be in; arrows are the only legal transitions. The key insight for beginners: a freshly uploaded video is **not watchable yet** — it sits in `Processing` until every rendition finishes, only then flipping to `Ready`. The `Failed` and `Blocked` branches are why this can't be a simple boolean `isReady` flag: real systems need *named* states with *guarded* transitions (e.g. you can only serve playback from `Ready`). This lifecycle is the contract the code below must enforce.

## 2.3 Subscriptions = the Observer pattern

When a channel publishes, every subscriber must be told. That's the textbook [Observer pattern](../Design%20Patterns/Behavioral/02_Observer.md): the `Channel` is the **subject**, subscribers are **observers**.

```mermaid
classDiagram
    class Channel { +subscribe(u); +publish(v) }
    class Subscriber { +onNewVideo(v)* }
    class User
    Channel o--> Subscriber : notifies many
    Subscriber <|.. User
```
**Reading the diagram.** `Channel o--> Subscriber` means the channel *holds a list of* subscribers (composition); `<|..` means `User` *implements* the `Subscriber` interface. The channel depends only on the **interface** — it never knows it's pushing to `User` objects specifically, so you could add an `EmailDigest` subscriber tomorrow with zero channel changes. There is deliberately **no arrow between users**: subscribers don't know each other, only the channel knows them. That missing arrow is the loose coupling Observer buys you.

## 2.4 Patterns and *why*

| Pattern | Where | Why |
|---------|-------|-----|
| **Observer** | channel → subscribers' feeds | one publish must notify many followers |
| **State** | video lifecycle | per-state rules (only `Ready` is playable) |
| **Strategy** | recommendation / rendition picking | swap "trending" vs "personalized"; swap ABR rule |
| **Composite** | comment threads | a comment is a tree of replies, treated uniformly |
| **Factory** | building renditions | encapsulate which encoder produces which variant |

---

# LEVEL 3 — Advanced: the runnable skeleton

We'll model upload → transcode → fan-out → watch, with a swappable recommendation **Strategy** and an Observer-based feed. Time and encoding are simulated so the program is deterministic.

```mermaid
classDiagram
    class Video { +title; +status; +renditions; +views }
    class Rendition { +label; +bitrate }
    class Channel { +subscribe(u); +upload(title) }
    class User { +onNewVideo(v); +watch(v, bandwidth) }
    class RecoStrategy { +rank(videos)* }
    Channel o--> Video : owns
    Video o--> Rendition : has many
    Channel o--> User : subscribers
    User ..> RecoStrategy : uses
```
**Reading the diagram.** Three composition (`o-->`) links show ownership: a `Channel` owns its `Video`s and its subscriber `User`s; a `Video` owns its `Rendition`s. The dashed `User ..> RecoStrategy` is a dependency — a user *uses* a swappable ranking rule to order their home feed without owning it. Read `Channel` as the hub: it both stores content (videos) and the audience (subscribers), which is exactly what makes the publish→fan-out step a one-liner.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <algorithm>

// ---------- Renditions: one video → many encoded variants ----------
struct Rendition { std::string label; int bitrate; };  // e.g. {"720p", 2500}

// ---------- Video: metadata + renditions + a lifecycle state ----------
struct Video {
    std::string title;
    std::string status = "PROCESSING";        // PROCESSING → READY (state machine, simplified)
    std::vector<Rendition> renditions;
    long views = 0;
    Video(std::string t): title(std::move(t)) {}
};

// ---------- Observer interface: anything that wants new-video alerts ----------
struct Subscriber {
    virtual void onNewVideo(const std::string& channel, Video& v) = 0;
    virtual ~Subscriber() = default;
};

// ---------- Strategy: how to rank a user's home feed ----------
struct RecoStrategy {
    virtual std::vector<Video*> rank(std::vector<Video*> v) = 0;
    virtual ~RecoStrategy() = default;
};
struct MostViewedFirst : RecoStrategy {                 // trending-style
    std::vector<Video*> rank(std::vector<Video*> v) override {
        std::sort(v.begin(), v.end(), [](Video* a, Video* b){ return a->views > b->views; });
        return v;
    }
};

// ---------- The "transcoder": one master → several renditions ----------
struct Transcoder {
    static void process(Video& v) {
        v.renditions = { {"360p", 800}, {"720p", 2500}, {"1080p", 5000} };
        v.status = "READY";                              // now playable
    }
};

// ---------- User: is a Subscriber AND can watch ----------
struct User : Subscriber {
    std::string name;
    std::vector<Video*> feed;                            // their subscription box
    explicit User(std::string n): name(std::move(n)) {}
    void onNewVideo(const std::string& channel, Video& v) override {
        feed.push_back(&v);
        std::cout << "  [feed] " << name << " sees \"" << v.title << "\" from " << channel << "\n";
    }
    void watch(Video& v, int bandwidth) {
        if (v.status != "READY") { std::cout << "  " << name << ": still processing...\n"; return; }
        // Adaptive bitrate: pick the highest rendition that fits the bandwidth.
        Rendition* best = nullptr;
        for (auto& r : v.renditions) if (r.bitrate <= bandwidth && (!best || r.bitrate > best->bitrate)) best = &r;
        v.views++;
        std::cout << "  " << name << " watches \"" << v.title << "\" @ "
                  << (best ? best->label : "144p (low)") << " (bw " << bandwidth << ")\n";
    }
};

// ---------- Channel: subject of the Observer pattern ----------
struct Channel {
    std::string name;
    std::vector<Subscriber*> subs;
    std::vector<std::unique_ptr<Video>> videos;
    explicit Channel(std::string n): name(std::move(n)) {}
    void subscribe(Subscriber* s) { subs.push_back(s); }
    Video& upload(const std::string& title) {
        auto v = std::make_unique<Video>(title);
        Transcoder::process(*v);                         // run the pipeline
        Video& ref = *v;
        videos.push_back(std::move(v));
        std::cout << name << " published \"" << title << "\" (renditions ready)\n";
        for (auto* s : subs) s->onNewVideo(name, ref);   // fan-out to subscribers
        return ref;
    }
};

int main() {
    Channel tech("TechWithAva");
    User bob("bob"), carol("carol");
    tech.subscribe(&bob);
    tech.subscribe(&carol);

    Video& v1 = tech.upload("LLD in 20 minutes");
    bob.watch(v1, 3000);     // 3000 bw → best ≤3000 is 720p
    carol.watch(v1, 600);    // 600 bw → nothing ≤600 → 144p fallback
    // v1 now has 2 views

    Video& v2 = tech.upload("Design Patterns crash course");
    bob.watch(v2, 9000);     // plenty of bw → 1080p
    carol.watch(v2, 5000);   // 5000 bw → 1080p (5000 ≤ 5000)
    bob.watch(v2, 9000);     // watch again → views++
    // v2 now has 3 views

    // Home-feed ranking via Strategy (trending order)
    std::vector<Video*> all = { &v1, &v2 };
    MostViewedFirst trending;
    std::cout << "\nbob's trending feed:\n";
    for (Video* v : trending.rank(all))
        std::cout << "  " << v->title << " (" << v->views << " views)\n";
}
```
**Output:**
```
TechWithAva published "LLD in 20 minutes" (renditions ready)
  [feed] bob sees "LLD in 20 minutes" from TechWithAva
  [feed] carol sees "LLD in 20 minutes" from TechWithAva
  bob watches "LLD in 20 minutes" @ 720p (bw 3000)
  carol watches "LLD in 20 minutes" @ 144p (low) (bw 600)
TechWithAva published "Design Patterns crash course" (renditions ready)
  [feed] bob sees "Design Patterns crash course" from TechWithAva
  [feed] carol sees "Design Patterns crash course" from TechWithAva
  bob watches "Design Patterns crash course" @ 1080p (bw 9000)
  carol watches "Design Patterns crash course" @ 1080p (bw 5000)
  bob watches "Design Patterns crash course" @ 1080p (bw 9000)

bob's trending feed:
  Design Patterns crash course (3 views)
  LLD in 20 minutes (2 views)
```

## 3.1 Dry run — trace the fan-out + ABR
```
tech.upload("LLD...")
  Transcoder.process → renditions {360p:800, 720p:2500, 1080p:5000}, status=READY
  loop subs → bob.onNewVideo, carol.onNewVideo  (fan-out, 2 feeds updated)
bob.watch(v1, 3000)
  candidates ≤3000: 360p(800), 720p(2500) → highest = 720p → v1.views=1
carol.watch(v1, 600)
  candidates ≤600: none → "144p (low)" fallback → v1.views=2
```
Swap `MostViewedFirst` for a `PersonalizedReco` and **nothing else changes** — Strategy doing its job. Add an `EmailDigest : Subscriber` and the `Channel` code is untouched — Observer doing its job.

## 3.2 Going to real scale (the senior-level part)

- **Storage vs metadata:** raw bytes live in **object storage** (S3-like) and are served by a **CDN** near the viewer; the database only stores `Video` metadata + URLs. Never stream video through your app server.
- **Transcoding is async:** uploading returns immediately with `status = PROCESSING`. A **queue** (Kafka/SQS) feeds a fleet of transcoder workers; when done they flip the status and emit an event. This is why the lifecycle needs real states.
- **Feed fan-out: push vs pull.** *Push* (fan-out-on-write) pre-computes each subscriber's feed at publish time — fast reads, but a creator with 50M subs causes a write storm. *Pull* (fan-out-on-read) builds the feed when the user opens the app — cheap writes, slower reads. Real systems go **hybrid**: push for normal channels, pull for celebrities. (Same trade-off as [Twitter](./10_Twitter.md).)
- **View counting:** exact counts at YouTube scale are impossible synchronously — counts are **eventually consistent**, aggregated from a stream, often approximate for huge numbers.
- **Recommendations:** the home feed is a separate ML service; your LLD just needs the `RecoStrategy` seam so it can call out to it.

---

# How this satisfies SOLID
- **S** — `Transcoder` only encodes, `Channel` only publishes/owns, `RecoStrategy` only ranks. One reason to change each.
- **O** — new feed ranking = new `RecoStrategy`; new alert channel = new `Subscriber`. No edits to existing classes.
- **L** — any `Subscriber` (User, EmailDigest) is substitutable wherever the channel notifies.
- **I** — `Subscriber` is a one-method interface (`onNewVideo`); `RecoStrategy` is one method (`rank`).
- **D** — `Channel` depends on the `Subscriber` abstraction, not concrete `User`; the feed depends on `RecoStrategy`, not a concrete algorithm.

---

# Interview Q&A bank (rehearse out loud)

**Q1. Why isn't a `Video` just a file path?**
Because one upload becomes many renditions (resolutions/bitrates) plus metadata, and it has a lifecycle (processing→ready). A `Video` is metadata that *points* at renditions stored on a CDN; modeling it as a single file blocks adaptive streaming and async transcoding.

**Q2. How does the subscription feed work — push or pull?**
Push (fan-out-on-write) pre-builds feeds for fast reads but explodes for huge channels; pull (fan-out-on-read) is cheap to write but slow to read. Production is hybrid: push for normal creators, pull for celebrities. I'd expose it behind an interface so the policy can change.

**Q3. Where does transcoding happen and why async?**
On a separate worker fleet fed by a queue. Upload returns instantly with `PROCESSING`; workers produce renditions then flip to `READY`. Synchronous transcoding would block the request for minutes.

**Q4. How do you pick which resolution to play?**
Adaptive bitrate: the player measures bandwidth and picks the highest rendition that fits, switching mid-playback as the network changes. In the model, that's a `Strategy` over the rendition list.

**Q5. How would you store comments with replies?**
As a tree (Composite): each comment can have child comments, and you render the thread recursively. Top-level comments are roots; replies are children.

**Q6. How are likes/views kept fast at scale?**
They're high-write counters → use async aggregation (stream + periodic rollup), accept eventual consistency, and cache hot counts. Don't `UPDATE videos SET views = views+1` on every play.

**Q7. How do you keep the design extensible for Shorts / live streams?**
Both are still `Video`-like content with different rendition/segment rules — model a `Content` abstraction and let `RegularVideo`, `Short`, `LiveStream` specialize. The feed/Observer machinery is reused unchanged.

---

# Pitfalls & curveballs
- **Treating bytes and metadata as one object** — the #1 mistake; they scale and change for totally different reasons. - **Synchronous fan-out to millions** — will time out; must be async and possibly hybrid. - **Exact view counts** — don't promise strong consistency on a global counter. - **Putting playback logic in `Video`** — keep playback in the player/Strategy, not the content object. - **Over-modeling early** — don't build a `LiveStream` hierarchy before you have one video working.

# Exercises
1. (beg) add a `Comment` class with replies (Composite) and print a thread indented. 2. (beg) add an `EmailDigest : Subscriber` that batches new videos — confirm `Channel` needs zero changes. 3. (mid) add a `PersonalizedReco : RecoStrategy` that boosts videos from channels the user watches most. 4. (mid) make `Video` a real `State` machine (`Processing`/`Ready`/`Blocked`) with classes, not a string. 5. (adv) sketch push-vs-pull fan-out: store per-user feeds vs build on read, and decide the celebrity threshold.

# 📚 References / further reading
- *System Design Interview Vol 2* (Alex Xu) — **Design YouTube** chapter (storage, transcoding, CDN).
- *Designing Data-Intensive Applications* (Kleppmann) — fan-out, eventual consistency, stream aggregation.
- Google SRE / YouTube engineering talks on adaptive bitrate streaming (DASH/HLS).
- [Observer](../Design%20Patterns/Behavioral/02_Observer.md), [State](../Design%20Patterns/Behavioral/05_State.md), [Strategy](../Design%20Patterns/Behavioral/01_Strategy.md), [Composite](../Design%20Patterns/Structural/04_Composite.md) pattern notes.

# ✅ Takeaways
YouTube = **content modeled as metadata + many renditions** (never one file), a **video lifecycle state machine**, **Observer** fan-out from channels to subscriber feeds, **Strategy** for recommendation and adaptive bitrate, and **Composite** comment threads. The senior story is *async transcoding via queues*, *CDN/object-storage for bytes*, and *push-vs-pull (hybrid) feed fan-out* with eventually-consistent counters.

➡ Next: [Spotify](./08_Spotify.md)
