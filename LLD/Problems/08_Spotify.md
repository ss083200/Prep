# Spotify — Designing a Music Player & Streaming Service

> **Goal:** Design the object model behind a music-streaming app (Spotify / Apple Music style). It looks simple ("just press play") but interviewers love it because it hides a clean **state machine** (the player: playing / paused / stopped), a **queue with shuffle & repeat** (a great Iterator/Strategy playground), **playlists**, and **recommendation/streaming** concerns. We start with what a "song" actually is, build a real player you can run, and finish with the scale story (CDN, offline, audio quality). Diagrams, runnable C++, SOLID, a Q&A bank, and references.

---

## 📖 Tiny Glossary (read first, 60 seconds)

- **Track / Song** = one piece of audio + metadata (title, artist, duration). Like YouTube, the *bytes* live elsewhere; the object is metadata + a URL.
- **Playlist** = an *ordered* list of tracks a user curates.
- **Queue (Up Next)** = what the player will play next. Distinct from a playlist — the queue is the live playback order.
- **Player** = the thing with play/pause/stop/next; it has a **current state**.
- **Shuffle** = play the queue in random order. **Repeat** = loop the queue (or one track).
- **Bitrate / quality** = audio encoding level (96/160/320 kbps); higher = better sound, more data.

---

# LEVEL 1 — Beginner: what are we modeling?

## 1.1 The "just an MP3" trap

A beginner models `Song = file.mp3` and `play() = openFile()`. Then the interviewer asks: *"pause and resume,"* *"play next automatically,"* *"shuffle,"* *"repeat one"* — and the single function explodes into a tangle of booleans (`isPaused`, `isShuffling`, `isStopped`...). The insight:

> **The player is a state machine, and the queue is a separate, swappable traversal.** Keep "what state am I in" away from "what plays next."

## 1.2 Pull the nouns out (entities)

> *A **user** opens a **playlist** of **tracks**, presses **play** on the **player**, which streams **audio**. They can **pause**, skip to the **next** track, toggle **shuffle** or **repeat**, and the player keeps a **queue**.*

Nouns → classes: `User`, `Track`, `Album`, `Artist`, `Playlist`, `Player`, `Queue`, plus *behaviours* `PlayerState` and `PlayOrder` (shuffle/sequential). The behaviours becoming classes is the key leap from beginner to intermediate.

## 1.3 The happy path

```
user picks "Focus" playlist (10 tracks)
   → player.loadQueue(playlist)
   → player.play()      → state: Playing, track 1 streaming
   → player.pause()     → state: Paused (position remembered)
   → player.play()      → resume from saved position
   → track ends         → queue.next() → track 2 auto-plays
```

🔑 **Remember:** the two hard ideas are *state* (play/pause/stop behave differently) and *order* (sequential vs shuffle vs repeat). Each becomes its own family of classes.

---

# LEVEL 2 — Intermediate: states, order, and patterns

## 2.1 The player is a State machine

```mermaid
stateDiagram-v2
    [*] --> Stopped
    Stopped --> Playing : play()
    Playing --> Paused : pause()
    Paused --> Playing : play()
    Playing --> Stopped : stop()
    Paused --> Stopped : stop()
    Playing --> Playing : next() / prev()
```
**Reading the diagram.** Rounded nodes are the three player modes; arrows are the only legal moves. The crucial detail: `play()` does *different things* depending on the current node — from `Stopped` it starts track 1; from `Paused` it *resumes* at the saved position. That "same button, different behaviour per state" is exactly why we use the [State pattern](../Design%20Patterns/Behavioral/05_State.md) instead of a pile of `if (isPaused)` checks. Note `pause()` is only reachable from `Playing` — you can't pause something that isn't playing, and the diagram makes that illegal transition simply *not exist*.

## 2.2 Play order is a Strategy

Sequential, shuffle, and repeat-one are three different ways to answer *"what's the next track?"* — a textbook [Strategy](../Design%20Patterns/Behavioral/01_Strategy.md). The player holds a `PlayOrder*` and never cares which one it is.

```mermaid
classDiagram
    class Player { +PlayerState state; +PlayOrder order; +play(); +next() }
    class PlayerState { +play(p)*; +pause(p)* }
    class PlayOrder { +next(queue, i)* }
    class Sequential
    class Shuffle
    Player o--> PlayerState : current
    Player o--> PlayOrder : strategy
    PlayOrder <|-- Sequential
    PlayOrder <|-- Shuffle
```
**Reading the diagram.** The `Player` holds **two** swappable collaborators via composition (`o-->`): a `PlayerState` (am I playing/paused?) and a `PlayOrder` (what's next?). Both are interfaces (note the `*` abstract methods), and the concretes hang below `PlayOrder`. This is the whole design: the player is a thin coordinator, while *behaviour that varies* (state transitions, next-track logic) lives in small pluggable objects. Toggle shuffle = swap the `PlayOrder` object; the player code never changes.

## 2.3 Patterns and *why*

| Pattern | Where | Why |
|---------|-------|-----|
| **State** | player play/pause/stop | each button behaves per-mode; transitions live in state classes |
| **Strategy** | play order (sequential/shuffle) & recommendation | swap "what plays next" without touching the player |
| **Iterator** | walking the queue | a clean cursor over tracks, independent of order |
| **Observer** | "now playing" UI, scrobbling | many widgets react when the track changes |
| **Composite** (opt) | nested playlists / folders | treat a folder of playlists like a single playlist |

---

# LEVEL 3 — Advanced: the runnable skeleton

A `Player` with a real State machine (`Stopped`/`Playing`/`Paused`) and a swappable `PlayOrder` Strategy. Output is deterministic.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>

// ---------- Track: metadata, not bytes ----------
struct Track { std::string title; std::string artist; int seconds; };

// ---------- Strategy: what's the next index in the queue? ----------
struct PlayOrder {
    virtual int next(int size, int current) = 0;   // -1 = end of queue
    virtual std::string name() const = 0;
    virtual ~PlayOrder() = default;
};
struct Sequential : PlayOrder {
    int next(int size, int cur) override { return (cur + 1 < size) ? cur + 1 : -1; }
    std::string name() const override { return "Sequential"; }
};
struct RepeatAll : PlayOrder {
    int next(int size, int cur) override { return (cur + 1) % size; }   // wraps around
    std::string name() const override { return "RepeatAll"; }
};

class Player;  // fwd

// ---------- State: play/pause/stop behave differently per state ----------
struct PlayerState {
    virtual void play(Player& p) = 0;
    virtual void pause(Player& p) = 0;
    virtual std::string name() const = 0;
    virtual ~PlayerState() = default;
};

// ---------- Player: the context, holds state + order + queue ----------
class Player {
    std::vector<Track> queue;
    int current = 0;
    std::unique_ptr<PlayerState> state;     // State pattern
    std::unique_ptr<PlayOrder> order;       // Strategy pattern
public:
    Player();                               // sets initial Stopped state below
    void setState(std::unique_ptr<PlayerState> s) { state = std::move(s); }
    void setOrder(std::unique_ptr<PlayOrder> o) {
        order = std::move(o);
        std::cout << "  [order = " << order->name() << "]\n";
    }
    void loadQueue(std::vector<Track> q) { queue = std::move(q); current = 0; }
    Track& nowPlaying() { return queue[current]; }

    void play()  { state->play(*this); }
    void pause() { state->pause(*this); }
    void next() {
        int n = order->next((int)queue.size(), current);
        if (n == -1) { std::cout << "  end of queue\n"; return; }
        current = n;
        std::cout << "  ▶ now playing: " << nowPlaying().title
                  << " — " << nowPlaying().artist << "\n";
    }
    std::string stateName() const { return state->name(); }
};

// ---------- Concrete states ----------
// Methods that construct *another* state are defined out-of-line below,
// once all three state types are complete (they reference each other).
struct Stopped : PlayerState {
    void play(Player& p) override;          // start from current track
    void pause(Player&) override { std::cout << "  (can't pause: stopped)\n"; }
    std::string name() const override { return "Stopped"; }
};
struct Paused : PlayerState {
    void play(Player& p) override;          // resume
    void pause(Player&) override { std::cout << "  (already paused)\n"; }
    std::string name() const override { return "Paused"; }
};
struct Playing : PlayerState {
    void play(Player&) override { std::cout << "  (already playing)\n"; }
    void pause(Player& p) override;
    std::string name() const override { return "Playing"; }
};
void Stopped::play(Player& p) {
    std::cout << "  ▶ play: " << p.nowPlaying().title << " — " << p.nowPlaying().artist << "\n";
    p.setState(std::make_unique<Playing>());
}
void Paused::play(Player& p) {
    std::cout << "  ⏯ resume: " << p.nowPlaying().title << "\n";
    p.setState(std::make_unique<Playing>());
}
void Playing::pause(Player& p) {
    std::cout << "  ⏸ paused: " << p.nowPlaying().title << "\n";
    p.setState(std::make_unique<Paused>());
}
Player::Player() : state(std::make_unique<Stopped>()), order(std::make_unique<Sequential>()) {}

int main() {
    Player p;
    p.loadQueue({
        {"Bohemian Rhapsody", "Queen", 354},
        {"Stairway to Heaven", "Led Zeppelin", 482},
        {"Hotel California", "Eagles", 391},
    });

    std::cout << "state=" << p.stateName() << "\n";
    p.play();                 // Stopped → Playing (track 1)
    p.pause();                // Playing → Paused
    p.play();                 // Paused → Playing (resume)
    p.next();                 // sequential → track 2
    p.next();                 // sequential → track 3
    p.next();                 // sequential → end of queue

    std::cout << "\nSwitch to RepeatAll and skip:\n";
    p.setOrder(std::make_unique<RepeatAll>());
    p.next();                 // from track 3 → wraps to track 1
}
```
**Output:**
```
state=Stopped
  ▶ play: Bohemian Rhapsody — Queen
  ⏸ paused: Bohemian Rhapsody
  ⏯ resume: Bohemian Rhapsody
  ▶ now playing: Stairway to Heaven — Led Zeppelin
  ▶ now playing: Hotel California — Eagles
  end of queue

Switch to RepeatAll and skip:
  [order = RepeatAll]
  ▶ now playing: Bohemian Rhapsody — Queen
```

## 3.1 Dry run — state + order working together
```
play()  @Stopped → "play: Bohemian..." → setState(Playing)
pause() @Playing → "paused: Bohemian" → setState(Paused)
play()  @Paused  → "resume: Bohemian" → setState(Playing)
next()  order=Sequential, cur=0, size=3 → 1 → "Stairway"
next()  cur=1 → 2 → "Hotel California"
next()  cur=2 → 1+2<3? no → -1 → "end of queue"
setOrder(RepeatAll)
next()  cur=2 → (2+1)%3 = 0 → "Bohemian" (wrapped)
```
Notice **two patterns cooperating**: State decides whether `play()` starts or resumes; Strategy decides what `next()` picks. Neither knows about the other.

## 3.2 Going to real scale (senior-level)

- **Streaming, not downloading:** audio is delivered as small **chunks** from a CDN; the player buffers ahead. The bytes never sit in your `Track` object.
- **Adaptive quality:** like video, pick a bitrate (96/160/320 kbps) from current bandwidth — another `Strategy`.
- **Offline mode:** downloaded tracks are encrypted on device; the `Track` gains a `source` (stream vs local) the player treats uniformly (polymorphism).
- **Recommendations / Discover Weekly:** a separate ML service; your LLD only needs a `RecoStrategy` seam returning a track list.
- **Gapless / crossfade:** the player pre-fetches the *next* track before the current ends — that's why a clean `Queue` + `PlayOrder` abstraction pays off.
- **Scrobbling / analytics:** every track-change fires an event → **Observer** listeners (history, "wrapped" stats, royalty counting).

---

# How this satisfies SOLID
- **S** — `Player` coordinates; `PlayerState` owns transition behaviour; `PlayOrder` owns next-track logic. One job each.
- **O** — add `Shuffle`/`RepeatOne` as new `PlayOrder`, add `Buffering` as a new `PlayerState` — no edits to `Player`.
- **L** — any `PlayerState` or `PlayOrder` is substitutable where the player uses the interface.
- **I** — `PlayerState` and `PlayOrder` are tiny, focused interfaces.
- **D** — `Player` depends on the `PlayerState`/`PlayOrder` abstractions, never on concrete states/orders.

---

# Interview Q&A bank

**Q1. Why model the player as a State machine instead of booleans?**
Because `play()`, `pause()`, `next()` behave differently per mode, and illegal combos (pausing while stopped) must be impossible. State classes encode behaviour + legal transitions; booleans let invalid combinations exist and scatter `if`s everywhere.

**Q2. How do shuffle and repeat fit without rewriting the player?**
They're `PlayOrder` strategies answering "what's the next index?" The player holds a `PlayOrder*` and calls `next()`. Swapping shuffle on/off swaps the object — zero player changes (Open/Closed).

**Q3. Playlist vs queue — what's the difference?**
A playlist is saved, curated, ordered content. The queue ("Up Next") is the *live* playback order, often seeded from a playlist but mutated by shuffle, "play next," and radio. Keeping them separate avoids corrupting the user's saved playlist.

**Q4. How is audio actually delivered?**
Chunked streaming from a CDN with client-side buffering and adaptive bitrate; offline = encrypted local cache. The `Track` stores metadata + a source descriptor, never the audio bytes.

**Q5. How do you implement crossfade / gapless playback?**
Pre-fetch and pre-decode the *next* track (from `PlayOrder.next()`) before the current finishes, then overlap/handoff. A clean queue abstraction makes "what's next" cheap to ask early.

**Q6. How would you add collaborative playlists?**
A `Playlist` becomes multi-owner with concurrent edits → needs conflict resolution (last-write-wins or CRDT-like merge) and change events via Observer so all clients update.

**Q7. Where does "Discover Weekly" live in your design?**
Outside the player, as a `RecoStrategy`/service returning a track list that seeds a queue. The player doesn't know how the list was made — it just plays it.

---

# Pitfalls & curveballs
- **Booleans instead of states** — leads to impossible combos and bug-prone `if` ladders. - **Mutating the saved playlist when shuffling** — shuffle the *queue*, not the playlist. - **Putting audio bytes in `Track`** — store metadata + source; stream the bytes. - **Coupling `next()` to a specific order** — always go through the `PlayOrder` interface. - **Forgetting "resume position"** — pause must remember the timestamp; that's player state, not track state.

# Exercises
1. (beg) add a `Shuffle : PlayOrder` (random next, no immediate repeats). 2. (beg) add a `RepeatOne : PlayOrder` that always returns the current index. 3. (mid) add a `Buffering` state and route `play()` through it before `Playing`. 4. (mid) fire an Observer event on every track change and add a `History` listener. 5. (adv) add adaptive bitrate as a `QualityStrategy` and pick a rendition from a simulated bandwidth.

# 📚 References / further reading
- Spotify Engineering Blog — playback, audio delivery, and recommendation write-ups.
- *Head First Design Patterns* — State & Strategy chapters (the player is the canonical example).
- [State](../Design%20Patterns/Behavioral/05_State.md), [Strategy](../Design%20Patterns/Behavioral/01_Strategy.md), [Iterator](../Design%20Patterns/Behavioral/04_Iterator.md), [Observer](../Design%20Patterns/Behavioral/02_Observer.md) pattern notes.
- Compare playback/lifecycle modeling with [Vending Machine](./03_Vending_Machine.md) and [YouTube](./07_YouTube.md).

# ✅ Takeaways
Spotify = a **State-machine player** (Stopped/Playing/Paused, where `play()` starts vs resumes) + a **Strategy play-order** (sequential/shuffle/repeat answering "what's next?") + a **queue** distinct from saved **playlists**, with **Observer** events on track changes. The senior story is *chunked CDN streaming*, *adaptive bitrate*, *offline encrypted cache*, and *recommendation as an external strategy* — all plugging into the same clean player core.

➡ Next: [E-commerce (Amazon)](./09_Ecommerce.md)
