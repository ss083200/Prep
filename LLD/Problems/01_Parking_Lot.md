# Parking Lot — The Classic LLD Warm-Up

> **Goal:** Design a parking lot system. This is the "hello world" of LLD interviews — simple enough to finish in 30 minutes, rich enough to show off entities, relationships, SOLID, and 2-3 patterns. We'll go through it the way you should in a real interview: clarify → model → choose patterns → code a runnable skeleton → dry run → handle the curveballs. Diagrams and full C++ throughout.

---

## 📖 Tiny Glossary (30 seconds)

- **Spot / Slot** = one parking space (compact, large, handicapped, electric).
- **Vehicle** = what parks (motorcycle, car, truck) — each needs a spot it fits in.
- **Ticket** = issued on entry, records spot + entry time; used to compute the fee on exit.
- **Pricing strategy** = the rule that turns "time parked" into "money owed" (flat, hourly, surge).

---

# LEVEL 1 — Beginner: clarify before you code

## 1.1 Gather requirements (say these out loud in an interview)

**Functional:**
- A vehicle enters, gets assigned an available spot that fits, and receives a ticket.
- On exit, the ticket determines the fee based on duration; the spot is freed.
- Multiple vehicle types (motorcycle, car, truck) and spot sizes.
- Multiple entry/exit gates; the lot tracks availability.

**Non-functional:** handle a full lot gracefully; pricing must be easy to change; support multiple floors later.

**The change they'll ask for next:** "Add electric spots with charging." / "Add surge pricing on weekends." / "Multiple floors." We'll design so these are *additions*, not *rewrites*.

🔑 **Remember:** *The nouns become classes; the rules-that-change become strategies.*

---

# LEVEL 2 — Intermediate: entities and relationships

## 2.1 Pull the nouns out

`ParkingLot`, `ParkingSpot`, `Vehicle`, `Ticket`, `PricingStrategy`, `Gate`.

```mermaid
classDiagram
    class ParkingLot { +parkVehicle(v); +unpark(ticket) }
    class ParkingSpot { +isFree; +canFit(v); +park(v) }
    class Vehicle { +type; +size }
    class Ticket { +spot; +entryTime }
    class PricingStrategy { +price(hours)* }

    ParkingLot o--> ParkingSpot : has many (composition)
    ParkingLot --> PricingStrategy : uses (strategy)
    ParkingLot ..> Ticket : issues
    Ticket --> ParkingSpot : refers to
    ParkingSpot ..> Vehicle : holds
```
**Reading the diagram.** The arrow *glyphs* carry the meaning: `o-->` (solid diamond) = **strong composition** (`ParkingLot` *owns* its `ParkingSpot`s — they're created and destroyed with it); a plain `-->` = a looser **uses / refers-to** link (`ParkingLot` *uses* a `PricingStrategy`, a `Ticket` *refers to* a `ParkingSpot`); and `..>` (dashed) = a transient **dependency** (`ParkingLot` *issues* `Ticket`s, a spot momentarily *holds* a `Vehicle`). Read the central `ParkingLot` box as the orchestrator: it owns spots, leans on a swappable pricing rule, and hands out tickets. The list below restates these in plain HAS-A / IS-A / uses terms.

**Relationships:**
- `ParkingLot` **HAS-A** collection of `ParkingSpot` → **composition** (spots die with the lot).
- `Car`/`Truck`/`Motorcycle` **IS-A** `Vehicle` → **inheritance**.
- `ParkingLot` **uses** a `PricingStrategy` → **composition + Strategy pattern** (swap the rule).

## 2.2 Patterns we'll use and *why*
| Pattern | Where | Why |
|---------|-------|-----|
| **Strategy** | pricing | the fee rule changes (flat/hourly/surge) without touching the lot |
| **Factory** | vehicle/spot creation | centralize "make the right object from a type" |
| **Singleton** | the lot (optional) | one shared lot instance/registry |

---

# LEVEL 3 — Advanced: the runnable skeleton

```cpp
#include <iostream>
#include <vector>
#include <memory>
#include <string>

// ---------- Vehicle hierarchy (IS-A) ----------
enum class Size { Small, Medium, Large };
struct Vehicle {
    std::string plate; Size size;
    Vehicle(std::string p, Size s):plate(p),size(s){}
    virtual ~Vehicle()=default;
};
struct Motorcycle : Vehicle { Motorcycle(std::string p):Vehicle(p,Size::Small){} };
struct Car        : Vehicle { Car(std::string p):Vehicle(p,Size::Medium){} };
struct Truck      : Vehicle { Truck(std::string p):Vehicle(p,Size::Large){} };

// ---------- Spot ----------
struct ParkingSpot {
    int id; Size size; Vehicle* occupant=nullptr;
    ParkingSpot(int i, Size s):id(i),size(s){}
    bool isFree() const { return occupant==nullptr; }
    bool canFit(const Vehicle& v) const { return isFree() && v.size <= size; } // small fits in big
    void park(Vehicle* v){ occupant=v; }
    void freeSpot(){ occupant=nullptr; }
};

// ---------- Pricing STRATEGY (the rule that changes) ----------
struct PricingStrategy { virtual int price(int hours) const = 0; virtual ~PricingStrategy()=default; };
struct FlatPricing   : PricingStrategy { int price(int) const override { return 50; } };
struct HourlyPricing : PricingStrategy { int price(int h) const override { return 20*h; } };

// ---------- Ticket ----------
struct Ticket {
    ParkingSpot* spot; int entryHour;
    Ticket(ParkingSpot* s, int h):spot(s),entryHour(h){}
};

// ---------- ParkingLot (HAS-A spots, USES a strategy) ----------
class ParkingLot {
    std::vector<ParkingSpot> spots;
    std::shared_ptr<PricingStrategy> pricing;
public:
    ParkingLot(std::shared_ptr<PricingStrategy> p):pricing(p){}
    void addSpot(int id, Size s){ spots.emplace_back(id,s); }
    void setPricing(std::shared_ptr<PricingStrategy> p){ pricing=p; } // swap rule at runtime

    std::unique_ptr<Ticket> park(Vehicle* v, int hour){
        for(auto& sp : spots)
            if(sp.canFit(*v)){
                sp.park(v);
                std::cout<<v->plate<<" parked at spot "<<sp.id<<"\n";
                return std::make_unique<Ticket>(&sp, hour);
            }
        std::cout<<"LOT FULL for "<<v->plate<<"\n";
        return nullptr;
    }
    int unpark(Ticket& t, int exitHour){
        int hours = exitHour - t.entryHour;
        int fee = pricing->price(hours);
        t.spot->freeSpot();
        std::cout<<"spot "<<t.spot->id<<" freed, fee="<<fee<<"\n";
        return fee;
    }
};

int main(){
    ParkingLot lot(std::make_shared<HourlyPricing>());
    lot.addSpot(1, Size::Small);
    lot.addSpot(2, Size::Large);

    Car car("KA-01"); Truck truck("KA-99"); Motorcycle bike("KA-07");

    auto t1 = lot.park(&car,  10);   // car needs Medium → fits Large spot 2
    auto t2 = lot.park(&bike, 10);   // bike Small → spot 1
    auto t3 = lot.park(&truck,10);   // Large → no free Large spot → FULL

    lot.unpark(*t1, 13);             // 3 hours * 20 = 60
    auto t4 = lot.park(&truck, 14);  // now spot 2 is free → truck parks
}
```
**Output:**
```
KA-01 parked at spot 2
KA-07 parked at spot 1
LOT FULL for KA-99
spot 2 freed, fee=60
KA-99 parked at spot 2
```
The truck initially fails (both spots taken), then parks at **spot 2** once the car leaves and frees it — proof that a freed spot becomes reusable.

---

## Dry run (trace it)
```
park(car,10):  spot1 Small? car Medium>Small no. spot2 Large? yes → park, ticket{spot2,10}
park(bike,10): spot1 Small? bike Small ok → park, ticket{spot1,10}
park(truck,10):spot1 occupied; spot2 occupied → LOT FULL
unpark(t1,13): hours=3 → HourlyPricing 20*3=60 → free spot2
park(truck,14):spot2 now free & Large → park
```

## How this satisfies SOLID
- **S** — `ParkingSpot` handles spot state, `Ticket` holds ticket data, `PricingStrategy` prices. One job each.
- **O** — add `SurgePricing : PricingStrategy` → no edit to `ParkingLot` (Open/Closed via Strategy).
- **L** — any `Vehicle` subtype works wherever `Vehicle` is expected.
- **I** — `PricingStrategy` is a tiny focused interface (just `price`).
- **D** — `ParkingLot` depends on the `PricingStrategy` *abstraction*, not a concrete rule.

## Pitfalls & interview curveballs
- **Concurrency**: two cars racing for the last spot → real systems need locking/atomic reservation. Mention it. - **Spot search is O(n)**: keep per-size free-lists/queues for O(1) assignment. - **Don't over-engineer**: only add floors/levels when asked. - **Electric spots**: add a `Spot` attribute or subtype + a strategy for charging fees — an *addition*, not a rewrite.

## Exercises
1. (beg) add a `SurgePricing` (2× on weekends) without changing `ParkingLot`. 2. (mid) add a `VehicleFactory` that builds the right `Vehicle` from a string type. 3. (adv) add per-size free-lists so `park()` is O(1); add multiple floors each with their own spots.

## ✅ Takeaways — Model nouns as classes; spots are composed into the lot; pricing varies → Strategy; creation → Factory; the design absorbs new spot/price types as additions (Open/Closed), which is exactly what interviewers probe.

➡ Next: [Elevator System](./02_Elevator_System.md)
