# 🚕 Design Uber / a Ride-Hailing System

> **Goal:** match a rider to the best nearby **driver**, walk the trip through its lifecycle (requested → assigned → in-progress → completed/cancelled), and compute a **fare** that can change with surge pricing — all with pluggable matching and pricing rules.

"Design Uber" is really two pluggable decisions wrapped around a state machine: **who do we match?** (a `MatchingStrategy`) and **what do we charge?** (a `PricingStrategy`). Get those two as swappable objects and the rest is a clean ride lifecycle.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Rider** | The person requesting a trip. |
| **Driver** | A car with a location and an *available* flag. |
| **Matching** | Picking which driver serves a request (nearest, highest-rated…). |
| **Surge** | A multiplier on fare when demand > supply. |
| **Ride** | One trip, with a status that moves forward over time. |
| **Dispatch** | The act of assigning a driver to a ride. |

One sentence: **a ride request asks a matching strategy for a driver, runs a state machine, and asks a pricing strategy for the fare.**

---

# LEVEL 1 — Beginner: the nouns, verbs, and the trip flow

Nouns → `Rider`, `Driver`, `Ride`, `Location`. Verbs → `request`, `match`, `assign`, `start`, `complete`, `cancel`.

```mermaid
flowchart LR
    A[Rider requests] --> B[Match a driver]
    B --> C[Assign driver]
    C --> D[Start trip]
    D --> E[Complete + charge fare]
```

**Reading the diagram.** A trip is a pipeline: the rider asks, the system finds a driver near the pickup, assigns them (marking the driver busy), starts the trip, and on arrival computes the fare and frees the driver. Two of these steps are *decisions* with multiple valid rules — **match** (nearest? best-rated?) and **fare** (normal? surge?) — which is exactly where Strategy plugs in.

### Why model `Location` and distance?

Matching needs a notion of "near". We use simple 2-D Euclidean distance ($\sqrt{(x_1-x_2)^2 + (y_1-y_2)^2}$) for clarity. Real systems use road-network distance/ETA and a geospatial index (geohash / quadtree), but the *interface* — "give me the best driver for this pickup" — is identical.

---

# LEVEL 2 — Intermediate: relationships, state machine, strategies

## Class relationships

```mermaid
classDiagram
    class RideService { +request(rider, pickup, drop, pricing) Ride }
    class Ride { +assign(d); +start(); +complete(fare); +cancel() }
    class Driver { +string name; +Location loc; +bool available }
    class MatchingStrategy { <<interface>> +match(drivers, pickup) Driver }
    class NearestDriver
    class PricingStrategy { <<interface>> +fare(distance) double }
    class NormalPricing
    class SurgePricing

    RideService --> MatchingStrategy : matches with
    RideService ..> Ride : creates
    RideService o--> Driver : pool of
    Ride --> Driver : assigned
    RideService ..> PricingStrategy : prices with
    MatchingStrategy <|.. NearestDriver
    PricingStrategy <|.. NormalPricing
    PricingStrategy <|.. SurgePricing
```

**Reading the diagram.** Legend: `<|..` implements, `-->` association, `o-->` owns, `..>` transient.

- `RideService --> MatchingStrategy` and `..> PricingStrategy`: the service is **handed** the rules it needs. Swap `NearestDriver` for `HighestRated` or `NormalPricing` for `SurgePricing` and the service code never changes.
- `RideService o--> Driver`: the service owns the **pool** of drivers (the available set it matches against).
- `Ride --> Driver`: a ride **refers to** its assigned driver (and flips `available`).
- The two strategy families on the right are the heart of the design — two independent axes of variation.

## The Ride state machine

```mermaid
stateDiagram-v2
    [*] --> REQUESTED
    REQUESTED --> DRIVER_ASSIGNED : assign()
    DRIVER_ASSIGNED --> IN_PROGRESS : start()
    IN_PROGRESS --> COMPLETED : complete()
    REQUESTED --> CANCELLED : cancel()
    DRIVER_ASSIGNED --> CANCELLED : cancel()
    COMPLETED --> [*]
    CANCELLED --> [*]
```

**Reading the diagram.** A ride marches forward through statuses, each transition guarded by a method. The interview-relevant rules baked in:

- You **can't** `start()` before a driver is assigned, and can't `complete()` before it's in progress — there are no arrows skipping ahead.
- `cancel()` is allowed *early* (REQUESTED, DRIVER_ASSIGNED) but **not** once `IN_PROGRESS` or `COMPLETED` — no cancel arrows leave those states.
- Cancelling or completing **frees the driver** (`available = true`) so they can take the next ride. Forgetting this leaks drivers out of the pool.

| Requirement | Pattern |
|-------------|---------|
| "Match nearest / best-rated / cheapest driver" | **Strategy** |
| "Normal vs surge vs flat pricing" | **Strategy** |
| "Ride moves requested→assigned→…" | **State** |
| "Notify rider + driver on status change" | **Observer** |
| "Build ride/driver/fare objects" | **Factory** (optional) |

---

# LEVEL 3 — Advanced: a runnable implementation

This program matches a rider to the **nearest available** driver, runs the ride to completion with **normal** pricing, then runs a second ride with **surge ×2** pricing — same service, swapped strategy.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <cmath>
#include <iomanip>

struct Location {
    double x, y;
    double distanceTo(const Location& o) const {
        return std::sqrt((x-o.x)*(x-o.x) + (y-o.y)*(y-o.y));
    }
};

struct Driver {
    std::string name;
    Location loc;
    bool available = true;
};

// ---------- Matching strategy ----------
struct MatchingStrategy {
    virtual Driver* match(std::vector<Driver>& drivers, const Location& pickup) = 0;
    virtual std::string name() const = 0;
    virtual ~MatchingStrategy() = default;
};
struct NearestDriver : MatchingStrategy {
    Driver* match(std::vector<Driver>& drivers, const Location& pickup) override {
        Driver* best = nullptr; double bestD = 1e9;
        for (auto& d : drivers) {
            if (!d.available) continue;
            double dist = d.loc.distanceTo(pickup);
            if (dist < bestD) { bestD = dist; best = &d; }
        }
        return best;
    }
    std::string name() const override { return "NearestDriver"; }
};

// ---------- Pricing strategy ----------
struct PricingStrategy {
    virtual double fare(double distance) const = 0;
    virtual std::string name() const = 0;
    virtual ~PricingStrategy() = default;
};
struct NormalPricing : PricingStrategy {
    double fare(double d) const override { return 2.0 + 1.5 * d; }    // base + per-km
    std::string name() const override { return "Normal"; }
};
struct SurgePricing : PricingStrategy {
    double mult;
    explicit SurgePricing(double m): mult(m) {}
    double fare(double d) const override { return (2.0 + 1.5 * d) * mult; }
    std::string name() const override { return "Surge x" + std::to_string((int)mult); }
};

// ---------- Ride (state machine) ----------
class Ride {
    std::string rider;
    std::string status = "REQUESTED";
    Driver* driver = nullptr;
    double fare_ = 0;
public:
    explicit Ride(std::string r): rider(std::move(r)) {}
    const std::string& state() const { return status; }

    void assign(Driver* d) {
        driver = d; driver->available = false; status = "DRIVER_ASSIGNED";
        std::cout << "  driver " << d->name << " assigned to " << rider
                  << " (status=" << status << ")\n";
    }
    void start() {
        if (status != "DRIVER_ASSIGNED") { std::cout << "  can't start\n"; return; }
        status = "IN_PROGRESS";
        std::cout << "  ride started (status=" << status << ")\n";
    }
    void complete(double fare) {
        if (status != "IN_PROGRESS") { std::cout << "  can't complete\n"; return; }
        status = "COMPLETED"; fare_ = fare;
        if (driver) driver->available = true;       // free the driver
        std::cout << std::fixed << std::setprecision(2);
        std::cout << "  ride completed, fare = $" << fare_ << " (status=" << status << ")\n";
    }
    void cancel() {
        if (status == "COMPLETED" || status == "IN_PROGRESS") {
            std::cout << "  too late to cancel (" << status << ")\n"; return;
        }
        if (driver) driver->available = true;
        status = "CANCELLED";
        std::cout << "  ride cancelled (status=" << status << ")\n";
    }
};

// ---------- Service ----------
class RideService {
    std::vector<Driver>& drivers;
    MatchingStrategy& matcher;
public:
    RideService(std::vector<Driver>& d, MatchingStrategy& m): drivers(d), matcher(m) {}

    std::unique_ptr<Ride> request(const std::string& rider, const Location& pickup,
                                  const Location& drop, PricingStrategy& pricing) {
        Driver* d = matcher.match(drivers, pickup);
        if (!d) { std::cout << "  no drivers available for " << rider << "\n"; return nullptr; }
        auto ride = std::make_unique<Ride>(rider);
        std::cout << rider << " requests ride (matcher=" << matcher.name() << ")\n";
        ride->assign(d);
        ride->start();
        double dist = pickup.distanceTo(drop);
        double fare = pricing.fare(dist);
        std::cout << std::fixed << std::setprecision(2);
        std::cout << "  trip distance=" << dist << ", pricing=" << pricing.name() << "\n";
        ride->complete(fare);
        return ride;
    }
};

int main() {
    std::vector<Driver> drivers = {
        {"Sam",  {0.0, 0.0}},
        {"Lee",  {3.0, 4.0}},
        {"Ravi", {1.0, 1.0}},
    };

    NearestDriver nearest;
    RideService service(drivers, nearest);

    NormalPricing normal;
    // Alice at (2,2) -> nearest available driver is Ravi (dist ~1.41)
    service.request("Alice", {2.0, 2.0}, {5.0, 6.0}, normal);

    std::cout << "\nPeak hour, surge x2:\n";
    SurgePricing surge(2);
    // Bob at (0,0) -> Sam is exactly there (dist 0) -> nearest
    service.request("Bob", {0.0, 0.0}, {3.0, 4.0}, surge);
}
```

**Output:**

```
Alice requests ride (matcher=NearestDriver)
  driver Ravi assigned to Alice (status=DRIVER_ASSIGNED)
  ride started (status=IN_PROGRESS)
  trip distance=5.00, pricing=Normal
  ride completed, fare = $9.50 (status=COMPLETED)

Peak hour, surge x2:
Bob requests ride (matcher=NearestDriver)
  driver Sam assigned to Bob (status=DRIVER_ASSIGNED)
  ride started (status=IN_PROGRESS)
  trip distance=5.00, pricing=Surge x2
  ride completed, fare = $19.00 (status=COMPLETED)
```

### Dry run — match then price

1. Drivers: Sam(0,0), Lee(3,4), Ravi(1,1), all available.
2. **Alice** pickup (2,2). Distances: Sam ≈ 2.83, Lee ≈ 2.24, **Ravi ≈ 1.41**. Nearest = Ravi → assigned, marked busy.
3. Trip (2,2)→(5,6): distance = $\sqrt{3^2+4^2} = 5$. Normal fare = $2 + 1.5×5 = 9.5$. Ride completes; Ravi freed.
4. **Bob** pickup (0,0). Sam is *exactly* at (0,0), distance 0 → nearest. Assigned.
5. Trip (0,0)→(3,4): distance 5. **Surge ×2** fare = $(2 + 1.5×5) × 2 = 9.5 × 2 = 19.0$.
6. Same `RideService`, same state machine — only the **PricingStrategy** changed, and the fare doubled. That's Strategy isolating *what varies*.

### Scaling notes (real Uber)

- **Geospatial matching.** Scanning all drivers is O(n). Real systems index drivers by **geohash / quadtree / H3 cells** so "drivers near pickup" is a cheap cell lookup.
- **ETA, not Euclidean.** Matching uses predicted road-network ETA, not straight-line distance.
- **Dispatch concurrency.** Two riders mustn't grab the same driver. Use atomic "claim" (compare-and-set on `available`) — the in-memory flag is the single-threaded analogue.
- **Surge as a signal.** Surge multiplier comes from a real-time supply/demand ratio per area; it's still a `PricingStrategy`, just data-driven.
- **Notifications.** Status changes push to rider + driver apps via Observer/WebSockets.

---

# How this satisfies SOLID

- **S — Single Responsibility.** `Driver` is data, `Ride` owns the lifecycle, `RideService` orchestrates, each strategy owns one decision.
- **O — Open/Closed.** Add `HighestRatedDriver` or `FlatPricing` as new strategies; `RideService`/`Ride` don't change.
- **L — Liskov.** Any `MatchingStrategy`/`PricingStrategy` substitutes behind its interface.
- **I — Interface Segregation.** Each strategy interface has a single method.
- **D — Dependency Inversion.** `RideService` depends on the strategy abstractions, not concrete `NearestDriver`/`SurgePricing`.

---

# Interview Q&A bank

**Q1. Which two decisions are pluggable, and via what pattern?**
Matching (nearest/best-rated) and pricing (normal/surge) — both Strategy, two independent axes.

**Q2. How do you find nearby drivers efficiently?**
Index drivers in a geospatial structure (geohash/quadtree/H3); look up the pickup's cell instead of scanning everyone.

**Q3. Two riders, one nearest driver — how do you avoid double-assigning?**
Atomically claim the driver (compare-and-set on `available`); the loser re-matches. Our `available` flag is the single-threaded version.

**Q4. Where does surge pricing live?**
A `SurgePricing` strategy whose multiplier is fed by a real-time demand/supply signal per area.

**Q5. Why does completing/cancelling a ride flip `available` back?**
So the driver returns to the matchable pool. Forgetting it permanently "loses" drivers.

**Q6. Can a rider cancel mid-trip?**
The state machine forbids cancelling from IN_PROGRESS/COMPLETED. Early cancels are allowed and free the driver.

**Q7. How do rider and driver get live updates?**
Observer: both subscribe to the ride; each status transition pushes an event (WebSocket/push).

---

# Pitfalls & curveballs

- **Not freeing the driver.** Forgetting `available = true` on complete/cancel slowly drains the pool.
- **Scanning all drivers.** Fine for a demo, O(n) at scale — use a geospatial index.
- **Euclidean = truth.** Straight-line distance ignores roads/traffic; production uses ETA.
- **Race on dispatch.** Without atomic claim, two rides grab the same driver.
- **Baking surge into the Ride.** Keep pricing in a Strategy; the ride shouldn't know surge math.

---

# Exercises

**Beginner**
1. Add a `HighestRatedDriver` matching strategy (drivers get a `rating`).
2. Add a `FlatPricing` strategy (fixed fare regardless of distance).

**Intermediate**
3. Add Observer so rider and driver both print each status transition.
4. Handle "no drivers available" gracefully with a retry-after-delay queue.

**Advanced**
5. Replace the linear scan with a grid/geohash index and match only within the pickup's cell + neighbours.
6. Make dispatch thread-safe with an atomic claim and simulate two riders racing for one driver.

---

# 📚 References / further reading
- Uber Engineering — H3 geospatial indexing & dispatch system write-ups.
- *Design Patterns* (GoF) — Strategy, State, Observer.
- *System Design Interview* (Alex Xu) — proximity service / ride-hailing chapters.

---

# ✅ Takeaways
- Ride-hailing = **two Strategy axes (matching + pricing)** around a **State** machine.
- Always **free the driver** on completion/cancel, or the pool leaks.
- Use a **geospatial index** (not a linear scan) and **atomic dispatch** at scale.
- Surge is just a data-driven `PricingStrategy` — the ride stays oblivious.

➡ Next: [Food Delivery (Swiggy / DoorDash)](./16_Food_Delivery.md)
