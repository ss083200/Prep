# Elevator System — Modeling a State Machine That Moves

> **Goal:** Design an elevator (lift) system. This problem is loved by interviewers because an elevator is a textbook **state machine** (idle / moving up / moving down) with a **scheduling** decision (which request to serve next) — perfect for the State and Strategy patterns, plus Observer for displays. We clarify → model → choose patterns → code a runnable skeleton → dry run → curveballs. Diagrams and full C++.

---

## 📖 Tiny Glossary (30 seconds)

- **Car / Cabin** = the box that moves between floors.
- **Request** = "someone wants to go from/to a floor." Two kinds: **hall call** (button in the hallway, has a direction) and **car call** (button inside the cabin, a target floor).
- **Direction** = Up / Down / Idle — the elevator's current movement state.
- **Scheduling / dispatch** = the algorithm deciding the *order* to serve requests (FCFS, nearest, SCAN/"elevator algorithm").

---

# LEVEL 1 — Beginner: clarify before you code

## 1.1 Requirements (say these out loud)

**Functional:**
- Floors 0..N. Buttons: hall calls (up/down) on each floor, car calls (target floor) inside.
- The elevator moves to serve requests and opens doors on arrival.
- Track current floor and direction.

**Non-functional:** the *scheduling policy must be swappable* (start FCFS, maybe upgrade to SCAN); support multiple elevators later; displays should update as it moves.

**The change they'll ask next:** "Optimize so it doesn't zig-zag" (→ swap the scheduler). "Add multiple elevators" (→ a dispatcher picks the best car). "Show the floor on every floor's display" (→ Observer).

🔑 **Remember:** *Movement = State machine. The 'which next?' rule = Strategy. Displays = Observer.*

---

# LEVEL 2 — Intermediate: entities, states, patterns

## 2.1 Entities
`Elevator`, `Request`, `Direction` (enum), `SchedulingStrategy`, `Display` (observer), `ElevatorState`.

## 2.2 The state machine
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> MovingUp : request above
    Idle --> MovingDown : request below
    MovingUp --> Idle : no more requests
    MovingDown --> Idle : no more requests
    MovingUp --> MovingUp : more above
    MovingDown --> MovingDown : more below
```
**Reading the diagram.** A **state machine**: rounded nodes are the *modes* the elevator can be in, `[*]` is the start, and each labelled arrow is a *transition* ("on this event, go there"). The two **self-loops** (`MovingUp --> MovingUp`, `MovingDown --> MovingDown`) are the key idea — while travelling, *more* same-direction requests keep it in the same mode rather than flip-flopping. It only returns to `Idle` when there's genuinely nothing left in that direction. Read it as the legal lifecycle the code must enforce; the scheduling strategy chooses *which* request to serve, but it can never move the machine along an arrow that isn't drawn here.

## 2.3 Patterns and *why*
| Pattern | Where | Why |
|---------|-------|-----|
| **State** | Idle/Up/Down behaviour | each mode acts differently; transitions live in the states |
| **Strategy** | scheduling (FCFS vs SCAN) | the "which request next" rule changes without touching the elevator |
| **Observer** | floor displays | many displays react when the elevator's floor changes |

```mermaid
classDiagram
    class Elevator { +addRequest(r); +step() }
    class SchedulingStrategy { +next(reqs, floor, dir)* }
    class Display { +update(floor)* }
    Elevator --> SchedulingStrategy : uses
    Elevator o--> Display : notifies
```
**Reading the diagram.** The `Elevator` is the **context** in the middle, wired to two collaborators by two different arrows. `Elevator --> SchedulingStrategy` (plain \"uses\") is a **Strategy** link — the elevator delegates the *which-floor-next* decision to a swappable algorithm (scan, nearest-first, etc.) and only knows the `next()` interface. `Elevator o--> Display` (composition, \"notifies\") is an **Observer** link — the elevator *owns* displays and pushes floor updates to them. Both collaborators are abstractions (note the `*` marking `next()` and `update()` abstract), so the elevator never names a concrete strategy or display: you can add a new scheduling rule or a new screen without editing `Elevator`.

---

# LEVEL 3 — Advanced: the runnable skeleton

```cpp
#include <iostream>
#include <vector>
#include <set>
#include <memory>
#include <algorithm>

enum class Dir { Up, Down, Idle };

// ---------- Scheduling STRATEGY (the rule that changes) ----------
struct Scheduler {
    // pick the next target floor from pending requests, given where we are & heading
    virtual int next(const std::set<int>& reqs, int floor, Dir dir) const = 0;
    virtual ~Scheduler()=default;
};
struct FCFS : Scheduler {                                   // serve in floor order (simple)
    int next(const std::set<int>& reqs, int, Dir) const override {
        return *reqs.begin();                               // smallest pending floor
    }
};
struct Nearest : Scheduler {                                // serve the closest request
    int next(const std::set<int>& reqs, int floor, Dir) const override {
        return *std::min_element(reqs.begin(), reqs.end(),
            [&](int a,int b){ return std::abs(a-floor) < std::abs(b-floor); });
    }
};

// ---------- Display OBSERVER ----------
struct Display { virtual void update(int floor, Dir d)=0; virtual ~Display()=default; };
struct FloorDisplay : Display {
    int floorNo; FloorDisplay(int f):floorNo(f){}
    void update(int floor, Dir) override { std::cout<<"  [display@"<<floorNo<<"] car at "<<floor<<"\n"; }
};

// ---------- Elevator (State via Dir + Strategy + Observer) ----------
class Elevator {
    int floor=0; Dir dir=Dir::Idle;
    std::set<int> requests;                                 // pending target floors
    std::shared_ptr<Scheduler> scheduler;
    std::vector<std::shared_ptr<Display>> displays;
public:
    Elevator(std::shared_ptr<Scheduler> s):scheduler(s){}
    void setScheduler(std::shared_ptr<Scheduler> s){ scheduler=s; } // swap policy live
    void attach(std::shared_ptr<Display> d){ displays.push_back(d); }
    void addRequest(int f){ if(f!=floor) requests.insert(f); }

    void notify(){ for(auto& d:displays) d->update(floor, dir); }

    void step(){                                            // one tick of the simulation
        if(requests.empty()){ dir=Dir::Idle; return; }
        int target = scheduler->next(requests, floor, dir);
        dir = (target>floor)? Dir::Up : Dir::Down;
        floor += (dir==Dir::Up)? 1 : -1;                    // move one floor
        notify();
        if(floor==target){
            std::cout<<"** doors open at "<<target<<" **\n";
            requests.erase(target);
        }
    }
    bool busy() const { return !requests.empty(); }
};

int main(){
    Elevator e(std::make_shared<FCFS>());
    e.attach(std::make_shared<FloorDisplay>(0));
    e.addRequest(3);
    e.addRequest(1);
    std::cout<<"-- FCFS (serves floor 1 first, it's the smallest) --\n";
    while(e.busy()) e.step();
}
```
**Output:**
```
-- FCFS (serves floor 1 first, it's the smallest) --
  [display@0] car at 1
** doors open at 1 **
  [display@0] car at 2
  [display@0] car at 3
** doors open at 3 **
```

---

## Dry run (trace it)
```
requests={1,3}, floor=0
step: FCFS.next → 1 (smallest). target>floor → Up. floor=1. notify. floor==1 → open, erase 1. requests={3}
step: FCFS.next → 3. Up. floor=2. notify. 2≠3.
step: FCFS.next → 3. Up. floor=3. notify. open, erase 3. requests={}
busy()=false → stop
```
Swap `FCFS` for `Nearest` (or a SCAN scheduler) and the *order of service changes* with **zero edits** to `Elevator`. That's the whole point.

## How this satisfies SOLID
- **S** — `Scheduler` decides order, `Display` shows state, `Elevator` coordinates. One job each.
- **O** — add a `ScanScheduler : Scheduler` → no edit to `Elevator` (Open/Closed via Strategy).
- **L** — any `Scheduler`/`Display` subtype is substitutable.
- **I** — `Scheduler` (just `next`) and `Display` (just `update`) are tiny focused interfaces.
- **D** — `Elevator` depends on the `Scheduler`/`Display` abstractions, not concretes.

## Pitfalls & interview curveballs
- **Direction-aware scheduling (SCAN)**: real elevators keep going one way serving all requests, then reverse — don't zig-zag. Implement as a `Scheduler`. - **Multiple elevators**: add a `Dispatcher` that picks the best car for a hall call (nearest/idle). - **Hall vs car calls**: hall calls carry a *direction*; model `Request{floor, dir}` for true SCAN. - **Concurrency/timing**: real systems are event/timer driven; the `step()` loop is a teaching simplification — say so.

## Exercises
1. (beg) switch the lot to `Nearest` and re-run; explain the new order. 2. (mid) add a second `FloorDisplay` and confirm both update (Observer). 3. (adv) implement a `ScanScheduler` that serves all requests in the current direction before reversing; then add a `Dispatcher` for 2 elevators.

## ✅ Takeaways — Elevator = State machine (Idle/Up/Down) + swappable scheduling **Strategy** + **Observer** displays; the elevator coordinates but delegates *policy*, so new schedulers/displays/elevators are additions, not rewrites.

➡ Back to: [LLD Problems](./README.md)
