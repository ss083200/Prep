# Observer — When One Changes, Everybody Hears About It

> **Goal:** Some objects need to react the moment another object changes — a spreadsheet chart redraws when a cell updates, subscribers get an email when a new video drops, the UI refreshes when data loads. Observer lets one object (the **subject**) keep a list of interested **observers** and automatically notify them all on change, without the subject knowing who they are. We start from manual polling/hard-wiring, then build a clean subscribe-and-notify system. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Subject** (a.k.a. publisher/observable) = the thing being watched (e.g. a `Channel`).
- **Observer** (a.k.a. subscriber/listener) = a thing that wants to know when the subject changes.
- **Subscribe / unsubscribe** = join or leave the notification list.
- **Notify** = the subject loops through its observers and calls each one's update method.
- **Loose coupling** = the subject knows only "something implements Observer," not the concrete classes.

---

# LEVEL 1 — Beginner: how do I tell everyone?

## 1.1 The problem

A YouTube channel uploads a video. Three users want to be told. The naive way hard-wires each user into the channel:

```cpp
struct Channel {
    User alice, bob, carol;                 // hard-coded subscribers 😩
    void upload(){ alice.notify(); bob.notify(); carol.notify(); }
};
```

Add a fourth user? Edit `Channel`. Remove one? Edit `Channel`. The channel is glued to *specific* users. The alternative — users constantly *asking* "any new video yet?" (polling) — wastes time and is always slightly stale.

🔑 **Remember:** *"Don't call us, we'll call you."* The subject pushes updates; observers don't poll.

---

# LEVEL 2 — Intermediate: a subscribe list + notify loop

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
struct Observer {                                   // OBSERVER interface
    virtual void update(const std::string& video)=0;
    virtual ~Observer()=default;
};
struct User : Observer {
    std::string name; User(std::string n):name(n){}
    void update(const std::string& v) override { std::cout<<name<<" got "<<v<<"\n"; }
};
struct Channel {                                    // SUBJECT
    std::vector<std::shared_ptr<Observer>> subs;
    void subscribe(std::shared_ptr<Observer> o){ subs.push_back(o); }
    void upload(const std::string& video){          // NOTIFY all
        for(auto& s:subs) s->update(video);
    }
};
int main(){
    Channel ch;
    ch.subscribe(std::make_shared<User>("alice"));
    ch.subscribe(std::make_shared<User>("bob"));
    ch.upload("Design Patterns 101");
    ch.subscribe(std::make_shared<User>("carol"));  // joins later
    ch.upload("Observer Deep Dive");
}
```
**Output:**
```
alice got Design Patterns 101
bob got Design Patterns 101
alice got Observer Deep Dive
bob got Observer Deep Dive
carol got Observer Deep Dive
```
`carol` only receives the *second* video — she subscribed after the first. The channel never names a single user; it just loops its list. Add/remove subscribers at runtime with zero edits to `Channel`.

---

# LEVEL 3 — Advanced: the push, drawn

```mermaid
sequenceDiagram
    participant Ch as Channel (subject)
    participant A as alice
    participant B as bob
    Ch->>A: update("video")
    Ch->>B: update("video")
```

```mermaid
classDiagram
    class Channel { +subscribe(o); +upload() }
    class Observer { +update() }
    class User
    Channel o--> Observer : list
    Observer <|-- User
```
**Reading the diagram.** `o-->` means `Channel` *holds a list of* `Observer` (composition); `<|--` means `User` *is an* `Observer` (inheritance). Read it top-down: the `Channel` (**subject**) knows only the `Observer` interface box — never the concrete `User`. When `upload()` runs, it walks its list and calls `update()` on each entry through that interface. Notice there is **no arrow between `User`s**: observers don't know about each other, only the subject knows them. That missing arrow is the "loose coupling" the pattern buys you — add or remove `User`s and nothing else in the diagram changes.

The subject depends on the *interface*, observers depend on nothing of each other → loose coupling.

```
upload("X") → for each sub → sub.update("X")
subscribe(carol) → list grows → next upload reaches carol too
```
Real uses: GUI event listeners, the publish/subscribe of message brokers, reactive state (`addEventListener`, RxJS, Redux store subscriptions), model→view updates in MVC.

## Pitfalls
- **Dangling observers**: if an observer is destroyed but not unsubscribed, the subject may call a dead pointer — use `weak_ptr` or an explicit `unsubscribe()`. - **Notification storms**: one change triggering cascades of updates. - Order of notification is usually undefined — don't rely on it.

## Exercises
1. (beg) add `unsubscribe()`. 2. (mid) make `update()` carry the subject's new state (e.g. temperature) — a weather station. 3. (adv) use `weak_ptr` so dead observers are skipped automatically.

## ✅ Takeaways — Observer = subject keeps a list of observers and notifies them on change; push instead of poll; loosely coupled; subscribers join/leave at runtime; mind dangling listeners.

➡ Next: [Command](./03_Command.md)
