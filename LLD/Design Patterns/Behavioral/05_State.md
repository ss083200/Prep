# State — Let an Object Change Its Behaviour When Its State Changes

> **Goal:** Some objects behave like a little machine: a traffic light, a vending machine, a media player, an order. What `play()` does depends on whether the player is *stopped*, *playing*, or *paused*. The naive way buries this in giant `if(state==...)` checks scattered everywhere. State puts each mode in its own class, so the object *delegates* to its current state — and switching modes is just swapping one object. We start from the if-soup, then carve out states. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **State** = a class representing one mode (e.g. `PlayingState`) with the behaviour for that mode.
- **Context** = the object that *has* a current state and forwards calls to it (e.g. `Player`).
- **Transition** = moving from one state to another (Playing → Paused).
- **State machine** = the set of states + the allowed transitions between them.

---

# LEVEL 1 — Beginner: the if/else state soup

## 1.1 The problem

A media player reacts to one button, `pressPlay()`, differently depending on its mode:

```cpp
void pressPlay(){
    if(state=="stopped")      { state="playing"; /* start */ }
    else if(state=="playing") { state="paused";  /* pause */ }   // 😩
    else if(state=="paused")  { state="playing"; /* resume */ }
}
// and pressStop() repeats the SAME if-ladder, and so does every other button
```

Every button method repeats this ladder. Add a "buffering" state? Edit *every* method. The transition rules are smeared across the whole class and easy to get inconsistent.

🔑 **Remember:** *"Don't ask what mode you're in — be the mode."* Let the current state object decide what happens.

---

# LEVEL 2 — Intermediate: each mode is its own class

```cpp
#include <iostream>
#include <memory>
struct Player;                                            // forward decl
struct State {                                            // STATE interface
    virtual void pressPlay(Player& p)=0;
    virtual ~State()=default;
};
struct Player {                                           // CONTEXT
    std::shared_ptr<State> state;
    void setState(std::shared_ptr<State> s){ state=s; }
    void pressPlay();                                     // delegates (defined below)
};
struct Playing : State { void pressPlay(Player& p) override; };
struct Paused  : State { void pressPlay(Player& p) override; };

void Playing::pressPlay(Player& p){ std::cout<<"pause\n"; p.setState(std::make_shared<Paused>()); }
void Paused::pressPlay (Player& p){ std::cout<<"resume\n"; p.setState(std::make_shared<Playing>()); }
void Player::pressPlay(){ state->pressPlay(*this); }      // forward to current state

int main(){
    Player p; p.setState(std::make_shared<Paused>());     // start paused
    p.pressPlay();   // resume → now Playing
    p.pressPlay();   // pause  → now Paused
    p.pressPlay();   // resume → now Playing
}
```
**Output:**
```
resume
pause
resume
```
`Player::pressPlay()` has **no if/else** — it just forwards to whatever state object it holds. Each state knows its own behaviour *and* which state comes next.

---

# LEVEL 3 — Advanced: the machine, drawn

```mermaid
stateDiagram-v2
    [*] --> Paused
    Paused --> Playing : pressPlay (resume)
    Playing --> Paused : pressPlay (pause)
```

```mermaid
classDiagram
    class Player { +State state; +pressPlay() }
    class State { +pressPlay(Player) }
    class Playing
    class Paused
    Player o--> State
    State <|-- Playing
    State <|-- Paused
```
**Reading the diagram.** `Player o--> State` means the player *holds one* current `State` object; `Playing`/`Paused` `<|--` *are* `State`s. The crucial thing to notice: `Player` points at the `State` **interface**, and the concrete states sit below it — so `Player.pressPlay()` just forwards to whatever state object currently fills the slot. Compare this with the [Strategy](./01_Strategy.md) diagram: it's the *same shape*. The difference is behavioural, not structural — here the **states swap themselves** (a `Playing` object replaces itself with a `Paused` object), which is why each concrete state also knows which state comes next.

Adding a `Buffering` state = write one class + wire its transitions; existing states barely change. Transition logic lives *with* each state, not smeared across the context.

```
state=Paused → pressPlay → "resume", setState(Playing)
state=Playing → pressPlay → "pause", setState(Paused)
```
Real uses: TCP connection states, vending machines, order lifecycle (placed→paid→shipped), game character AI, UI wizards. **State vs Strategy:** same structure, different intent — Strategy is *picked by the client*; State *transitions itself* and the states know about each other.

## Pitfalls
- States referencing each other can create tangled dependencies — keep transitions explicit. - Lots of states = lots of classes (worth it when behaviour genuinely differs per mode). - Beware creating a new state object on every transition if it's hot — share/reuse stateless ones.

## Exercises
1. (beg) add a `Stopped` state where `pressPlay` starts playing. 2. (mid) add a `pressStop()` to all states. 3. (adv) model a traffic light (Red→Green→Yellow→Red) with a `next()` tick.

## ✅ Takeaways — State = one class per mode; the context delegates to its current state; transitions live inside states; replaces sprawling if/else state checks with a clean state machine.

➡ Next: [Template Method](./06_Template_Method.md)
