# BookMyShow — Booking Seats Without Double-Selling Them

> **Goal:** Design a movie-ticket booking system (BookMyShow / Fandango style). The headline challenge that makes this problem *interesting* is **concurrency**: two users must never book the same seat. We clarify → model → choose patterns → handle the race condition (the part interviewers actually grade) → code a runnable skeleton → dry run → curveballs. Diagrams and full C++.

---

## 📖 Tiny Glossary (30 seconds)

- **Show** = a specific movie playing in a specific screen at a specific time.
- **Seat** = a chair in a screen; for a given show it's Available / Locked / Booked.
- **Seat lock** = a short-lived hold (e.g. 5 min) so a user can pay before the seat is offered to anyone else.
- **Race condition** = two users grabbing the same seat at the same instant; the bug we must prevent.

---

# LEVEL 1 — Beginner: clarify before you code

## 1.1 Requirements (say these out loud)

**Functional:**
- Browse cities → cinemas → movies → shows. Pick seats for a show. Pay. Get a booking.
- A seat for a show can be booked by **at most one** user.
- Payment can fail → seat must be released.

**Non-functional (the real meat):** **concurrency** — many users hit the *same* popular show. We need correctness under contention. Also: a seat held but unpaid should auto-release after a timeout.

**The change they'll ask next:** "Two people click the last seat simultaneously — what happens?" (→ locking). "User abandons payment — when does the seat free up?" (→ lock expiry). "Add dynamic pricing." (→ Strategy).

🔑 **Remember:** *The whole problem is 'don't sell one seat twice.' Everything else is data modeling.*

---

# LEVEL 2 — Intermediate: entities and the seat lifecycle

## 2.1 Entities
`City`, `Cinema`, `Screen`, `Movie`, `Show`, `Seat`, `ShowSeat` (seat's state *for one show*), `Booking`, `SeatLockManager`, `PaymentStrategy`.

> Key modeling insight: a `Seat` is physical (row/col). Its *bookability* is **per show**, so we track state on a `ShowSeat`, not the `Seat` itself. One seat, many shows, independent states.

## 2.2 Seat state lifecycle (per show)
```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Locked : lock() (user selects, pays within N min)
    Locked --> Booked : payment success
    Locked --> Available : timeout / payment fail
    Booked --> [*]
```
**Reading the diagram.** Each rounded node is a status a *single seat* can hold; arrows are the only legal moves. The branch out of `Locked` is the crux: a lock either becomes `Booked` (payment success) **or** falls back to `Available` (`timeout / payment fail`). That fork is what prevents a seat from being stuck forever when a user abandons checkout — the lock is temporary by design. `Booked --> [*]` marks a terminal state for this booking flow. Keep this lifecycle in mind when reading the concurrency code below: the `SeatLockManager` exists precisely to make the `Available --> Locked` step atomic so two users can't both take that first arrow.

```mermaid
classDiagram
    class Show { +movie; +screen; +time; +showSeats }
    class ShowSeat { +seat; +status }
    class SeatLockManager { +lock(show,seats,user); +unlock() }
    class Booking { +show; +seats; +status }
    class PaymentStrategy { +pay(amount)* }
    Show o--> ShowSeat : has many
    Booking --> Show
    Booking --> PaymentStrategy : uses
    SeatLockManager ..> ShowSeat : guards
```
**Reading the diagram.** Start at `Booking` (what a user is trying to create). It points to a `Show` (which show) and `--> PaymentStrategy` (\"uses\") — that plain arrow is the **Strategy** seam, letting card/UPI/wallet plug in interchangeably. The `Show o--> ShowSeat` diamond means a show *owns* its seats. The most important box for correctness is `SeatLockManager`, joined by a **dashed** `..> ShowSeat : guards` — a dependency, not ownership: it doesn't *contain* seats, it *arbitrates* access to them so two users can't grab seat 5A at once. Read that dashed \"guards\" arrow as the concurrency boundary; everything about the race fix below hangs off it.

## 2.3 Patterns and *why*
| Pattern | Where | Why |
|---------|-------|-----|
| **Strategy** | payment (card/UPI/wallet) | payment method varies; new ones are additions |
| **State** | ShowSeat status | Available/Locked/Booked with clear transitions |
| **Singleton** | SeatLockManager | one authority arbitrating locks across all requests |

---

# LEVEL 3 — Advanced: the runnable skeleton (with the race fixed)

The crucial part is that **lock-and-check must be atomic**. In C++ we guard the seat map with a `std::mutex` so the "is it free? then take it" step can't be interleaved.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <unordered_map>
#include <mutex>

enum class SeatStatus { Available, Locked, Booked };

// ---------- Payment STRATEGY ----------
struct PaymentStrategy { virtual bool pay(int amount)=0; virtual ~PaymentStrategy()=default; };
struct CardPayment : PaymentStrategy { bool pay(int a) override { std::cout<<"  paid "<<a<<" by card\n"; return true; } };
struct FailingPayment : PaymentStrategy { bool pay(int) override { std::cout<<"  payment FAILED\n"; return false; } };

// ---------- Show with per-show seat states ----------
struct Show {
    std::string movie; int seatCount;
    std::vector<SeatStatus> seats;      // index = seat number
    Show(std::string m, int n):movie(m),seatCount(n),seats(n,SeatStatus::Available){}
};

// ---------- SeatLockManager (SINGLETON, the concurrency authority) ----------
class SeatLockManager {
    std::mutex mtx;                     // serializes the check-then-take
    SeatLockManager()=default;
public:
    static SeatLockManager& instance(){ static SeatLockManager m; return m; }

    // Atomically try to lock ALL requested seats; all-or-nothing.
    bool lockSeats(Show& show, const std::vector<int>& wanted, const std::string& user){
        std::lock_guard<std::mutex> guard(mtx);          // critical section
        for(int s : wanted)                              // 1) check every seat is free
            if(s<0 || s>=show.seatCount || show.seats[s]!=SeatStatus::Available){
                std::cout<<user<<": seat "<<s<<" not available → abort\n";
                return false;
            }
        for(int s : wanted) show.seats[s]=SeatStatus::Locked;  // 2) take them all
        std::cout<<user<<": locked seats ";
        for(int s:wanted) std::cout<<s<<" "; std::cout<<"\n";
        return true;
    }
    void unlock(Show& show, const std::vector<int>& seats){
        std::lock_guard<std::mutex> guard(mtx);
        for(int s:seats) show.seats[s]=SeatStatus::Available;
    }
    void confirm(Show& show, const std::vector<int>& seats){
        std::lock_guard<std::mutex> guard(mtx);
        for(int s:seats) show.seats[s]=SeatStatus::Booked;
    }
};

// ---------- Booking flow ----------
bool book(Show& show, const std::vector<int>& seats, const std::string& user,
          PaymentStrategy& pay, int price){
    auto& mgr = SeatLockManager::instance();
    if(!mgr.lockSeats(show, seats, user)) return false;   // someone else got them
    if(pay.pay(price * seats.size())){
        mgr.confirm(show, seats);
        std::cout<<user<<": BOOKED ✅\n";
        return true;
    } else {
        mgr.unlock(show, seats);                          // payment failed → release
        std::cout<<user<<": released seats after payment fail\n";
        return false;
    }
}

int main(){
    Show show("Inception", 5);                            // seats 0..4
    CardPayment card; FailingPayment broke;

    std::vector<int> wanted = {2,3};
    book(show, wanted, "alice", card, 100);               // alice locks 2,3, pays → booked
    book(show, wanted, "bob",   card, 100);               // bob wants same → not available
    book(show, {4}, "carol", broke, 100);                 // carol locks 4, payment fails → released
    book(show, {4}, "dave",  card, 100);                  // dave can now book 4
}
```
**Output:**
```
alice: locked seats 2 3
  paid 200 by card
alice: BOOKED ✅
bob: seat 2 not available → abort
carol: locked seats 4
  payment FAILED
carol: released seats after payment fail
dave: locked seats 4
  paid 100 by card
dave: BOOKED ✅
```

---

## Dry run (the race, resolved)
```
alice book{2,3}: lock acquires mutex → both Available → set both Locked → release mutex → pay 200 ok → confirm Booked
bob   book{2,3}: lock acquires mutex → seat 2 == Booked → abort (no double-sell ✅)
carol book{4}:   lock → 4 Available → Locked → pay FAILS → unlock → 4 back to Available
dave  book{4}:   lock → 4 Available again → Locked → pay ok → Booked
```
The `mutex` makes "check all free **and** take all" a single indivisible step — so two simultaneous bookers can't both pass the check. That's the entire correctness argument.

## How this satisfies SOLID
- **S** — `SeatLockManager` only arbitrates locks; `PaymentStrategy` only pays; `Show` only holds seat state.
- **O** — add `UpiPayment : PaymentStrategy` → no edit to the booking flow.
- **L** — any `PaymentStrategy` works in `book()`.
- **I** — `PaymentStrategy` is a one-method interface.
- **D** — `book()` depends on the `PaymentStrategy` abstraction; the lock manager is accessed via its interface.

## Pitfalls & interview curveballs
- **Lock expiry**: a real lock has a TTL (e.g. 5 min) so abandoned carts auto-release — store a timestamp and a background sweeper, or check expiry on access. - **Distributed system**: one process + `mutex` is the teaching model; at scale you need a *distributed lock* (Redis `SETNX`, DB row lock, or optimistic versioning). Say this explicitly. - **All-or-nothing**: lock *all* requested seats or none, else users hold partial sets and deadlock-ish starvation appears. - **Idempotent payments**: retries shouldn't double-charge.

## Exercises
1. (beg) add a `UpiPayment` strategy and book with it. 2. (mid) add a lock `timestamp` and an `isExpired()` check that frees stale locks before a new lock attempt. 3. (adv) simulate two threads calling `book()` for the same seats with `std::thread` and confirm exactly one succeeds.

## ✅ Takeaways — BookMyShow = per-show seat state (Available/Locked/Booked) + an atomic **SeatLockManager** (mutex/distributed lock) that prevents double-selling + **Strategy** payments; the lock's check-then-take must be a single critical section — that's the heart of the problem.

➡ Back to: [LLD Problems](./README.md)
