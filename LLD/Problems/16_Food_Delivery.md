# 🍕 Design a Food Delivery System (Swiggy / DoorDash)

> **Goal:** let a customer order from a **restaurant**, track the order live through its lifecycle (placed → accepted → preparing → out-for-delivery → delivered), and have the platform **assign a delivery agent** — with the customer's app updating automatically at every step.

Food delivery is a **three-party** system (customer, restaurant, delivery agent), which makes it a perfect showcase for **Observer** (the customer's "track your order" screen) layered on a **State** machine, with a pluggable **assignment Strategy** for picking a courier. It looks like Uber but the lifecycle is richer and the *restaurant* is a first-class actor.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Restaurant** | Has a name and a menu (item → price). |
| **Order** | Items + total + a status that moves forward. |
| **Delivery agent** | A courier with a *free/busy* flag. |
| **Assignment** | Choosing which agent picks up the order. |
| **Observer** | The customer's app, auto-updated on each status change. |
| **Track order** | The live status screen the customer watches. |

One sentence: **an order is a state machine that broadcasts every transition to whoever is watching (the customer), while the platform slots in a delivery agent at the right moment.**

---

# LEVEL 1 — Beginner: three parties, one order

```mermaid
flowchart LR
    C[Customer places order] --> R[Restaurant accepts + prepares]
    R --> A[Agent picks up]
    A --> D[Delivered]
    C -. watches status .-> T[(Track screen)]
```

**Reading the diagram.** Solid arrows = the order's journey across three parties: the customer starts it, the restaurant accepts and cooks, an agent carries it, and it's delivered. The dotted arrow is the key UX: the customer **watches** the status the whole time. That "auto-updating watcher" is the **Observer** pattern — the order doesn't know *who* is watching, it just announces each change.

### Why is the restaurant a separate actor?

Unlike a ride (driver + rider), food delivery has a **middle party that controls timing**: the restaurant decides when it *accepts* and when food is *ready*. The order can't go "out for delivery" until prep is done. Modelling the restaurant's accept/prepare steps explicitly is what separates this from a generic two-party flow.

---

# LEVEL 2 — Intermediate: relationships, state machine, patterns

## Class relationships

```mermaid
classDiagram
    class FoodPlatform { +placeOrder(rest, items, customer) Order; +assignAgent() Agent }
    class Order { +accept(); +prepare(); +assign(a); +deliver(); +cancel() }
    class Restaurant { +string name; +menu; +priceOf(item) }
    class Agent { +string name; +bool free }
    class OrderObserver { <<interface>> +onStatus(id, status) }
    class CustomerApp
    class AssignStrategy { <<interface>> +pick(agents) Agent }
    class FirstFreeAgent

    FoodPlatform ..> Order : creates
    FoodPlatform o--> Agent : pool of
    FoodPlatform --> AssignStrategy : assigns via
    FoodPlatform ..> Restaurant : prices from
    Order o--> OrderObserver : notifies
    Order --> Agent : carried by
    OrderObserver <|.. CustomerApp
    AssignStrategy <|.. FirstFreeAgent
```

**Reading the diagram.** Legend: `<|..` implements, `-->` association, `o-->` owns, `..>` transient.

- `Order o--> OrderObserver`: the order **holds** a list of observers and **pushes** every status change to them. `CustomerApp` implements that interface — that's the live tracking.
- `FoodPlatform --> AssignStrategy`: courier selection is **pluggable** (first-free now, nearest/highest-rated later) without touching the platform.
- `Order --> Agent`: the order **refers to** its agent and flips the agent's `free` flag at pickup/delivery.
- `FoodPlatform ..> Restaurant`: the platform reads menu prices to compute the total; it doesn't own the restaurant.

## The Order state machine

```mermaid
stateDiagram-v2
    [*] --> PLACED
    PLACED --> ACCEPTED : restaurant accept()
    ACCEPTED --> PREPARING : prepare()
    PREPARING --> OUT_FOR_DELIVERY : assign(agent)
    OUT_FOR_DELIVERY --> DELIVERED : deliver()
    PLACED --> CANCELLED : cancel()
    ACCEPTED --> CANCELLED : cancel()
    PREPARING --> CANCELLED : cancel()
    DELIVERED --> [*]
    CANCELLED --> [*]
```

**Reading the diagram.** Each box is a status; each arrow a guarded transition. The rules an interviewer probes:

- An agent can only be assigned **after** the food is `PREPARING` — you don't dispatch a courier before there's something to carry (no arrow from PLACED/ACCEPTED to OUT_FOR_DELIVERY).
- `cancel()` is allowed *before* pickup (PLACED, ACCEPTED, PREPARING) but **not** once `OUT_FOR_DELIVERY` or `DELIVERED` — the food's already on the move.
- Delivering or cancelling **frees the agent** so they can take the next order.

| Requirement | Pattern |
|-------------|---------|
| "Customer sees live status updates" | **Observer** |
| "Order moves placed→accepted→…→delivered" | **State** |
| "Assign first-free / nearest / best-rated agent" | **Strategy** |
| "Menu of items / combos" | **Composite** (extension) |
| "Build orders/agents uniformly" | **Factory** (optional) |

---

# LEVEL 3 — Advanced: a runnable implementation

The program places an order (priced from the menu), the restaurant accepts and prepares it, the platform assigns the first free agent, the order is delivered, and a late cancel is rejected — with the customer's app printing every transition via Observer.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <unordered_map>
#include <iomanip>

// ---------- Observer: anyone watching an order ----------
struct OrderObserver {
    virtual void onStatus(const std::string& orderId, const std::string& status) = 0;
    virtual ~OrderObserver() = default;
};
struct CustomerApp : OrderObserver {
    std::string who;
    explicit CustomerApp(std::string w): who(std::move(w)) {}
    void onStatus(const std::string& id, const std::string& s) override {
        std::cout << "   \U0001F4F1 " << who << " sees: order " << id << " -> " << s << "\n";
    }
};

// ---------- Restaurant + menu ----------
struct Restaurant {
    std::string name;
    std::unordered_map<std::string,double> menu;
    double priceOf(const std::string& item) const {
        auto it = menu.find(item); return it == menu.end() ? 0.0 : it->second;
    }
};

// ---------- Delivery agent ----------
struct Agent {
    std::string name;
    bool free = true;
};

// ---------- Assignment strategy ----------
struct AssignStrategy {
    virtual Agent* pick(std::vector<Agent>& agents) = 0;
    virtual std::string name() const = 0;
    virtual ~AssignStrategy() = default;
};
struct FirstFreeAgent : AssignStrategy {
    Agent* pick(std::vector<Agent>& agents) override {
        for (auto& a : agents) if (a.free) return &a;
        return nullptr;
    }
    std::string name() const override { return "FirstFreeAgent"; }
};

// ---------- Order (state machine + observer broadcaster) ----------
class Order {
    std::string id;
    std::string status = "PLACED";
    std::vector<std::pair<std::string,int>> items;  // (item, qty)
    double total = 0;
    Agent* agent = nullptr;
    std::vector<OrderObserver*> observers;
    void setStatus(const std::string& s) {          // single choke point
        status = s;
        for (auto* o : observers) o->onStatus(id, s);
    }
public:
    Order(std::string oid, std::vector<std::pair<std::string,int>> its, double t)
        : id(std::move(oid)), items(std::move(its)), total(t) {}
    void subscribe(OrderObserver* o) { observers.push_back(o); }
    const std::string& state() const { return status; }
    double amount() const { return total; }

    void accept()  { if (status=="PLACED") setStatus("ACCEPTED");
                     else std::cout << "   restaurant can't accept (" << status << ")\n"; }
    void prepare() { if (status=="ACCEPTED") setStatus("PREPARING"); }
    void assign(Agent* a) {
        if (status != "PREPARING") { std::cout << "   can't assign yet\n"; return; }
        agent = a; a->free = false;
        std::cout << "   agent " << a->name << " picked up order " << id << "\n";
        setStatus("OUT_FOR_DELIVERY");
    }
    void deliver() {
        if (status != "OUT_FOR_DELIVERY") { std::cout << "   can't deliver\n"; return; }
        if (agent) agent->free = true;              // free the courier
        setStatus("DELIVERED");
    }
    void cancel() {
        if (status=="OUT_FOR_DELIVERY" || status=="DELIVERED") {
            std::cout << "   too late to cancel (" << status << ")\n"; return;
        }
        if (agent) agent->free = true;
        setStatus("CANCELLED");
    }
};

// ---------- Platform service ----------
class FoodPlatform {
    std::vector<Agent>& agents;
    AssignStrategy& assigner;
    int counter = 500;
public:
    FoodPlatform(std::vector<Agent>& a, AssignStrategy& s): agents(a), assigner(s) {}

    std::unique_ptr<Order> placeOrder(const Restaurant& r,
                                      const std::vector<std::pair<std::string,int>>& items,
                                      OrderObserver* customer) {
        double total = 0;
        for (auto& [item, qty] : items) total += r.priceOf(item) * qty;
        auto order = std::make_unique<Order>("FD-" + std::to_string(++counter), items, total);
        order->subscribe(customer);
        std::cout << std::fixed << std::setprecision(2);
        std::cout << "Order placed at " << r.name << ", total=$" << total << "\n";
        return order;
    }

    Agent* assignAgent() { return assigner.pick(agents); }
};

int main() {
    Restaurant pizza{"Pizza Palace", {{"Margherita", 8.0}, {"Coke", 2.0}, {"Garlic Bread", 4.0}}};

    std::vector<Agent> agents = { {"Tom"}, {"Nina"} };
    FirstFreeAgent strat;
    FoodPlatform platform(agents, strat);

    CustomerApp alice("Alice");
    auto order = platform.placeOrder(pizza, {{"Margherita", 2}, {"Coke", 1}}, &alice);

    order->accept();                  // restaurant accepts
    order->prepare();                 // cooking
    Agent* a = platform.assignAgent();
    order->assign(a);                 // courier picks up
    order->deliver();
    order->cancel();                  // too late

    std::cout << "Final: " << order->state() << ", paid $" << order->amount() << "\n";
}
```

**Output:**

```
Order placed at Pizza Palace, total=$18.00
   📱 Alice sees: order FD-501 -> ACCEPTED
   📱 Alice sees: order FD-501 -> PREPARING
   agent Tom picked up order FD-501
   📱 Alice sees: order FD-501 -> OUT_FOR_DELIVERY
   📱 Alice sees: order FD-501 -> DELIVERED
   too late to cancel (DELIVERED)
Final: DELIVERED, paid $18.00
```

### Dry run — watch the broadcast

1. Order priced from menu: `2 × Margherita ($8) + 1 × Coke ($2) = $18.00`. Customer `alice` subscribed.
2. `accept()` → PLACED→ACCEPTED → Alice's app prints the update (Observer fired).
3. `prepare()` → ACCEPTED→PREPARING → app updates.
4. `assignAgent()` returns Tom (first free); `assign(Tom)` marks Tom busy and moves to OUT_FOR_DELIVERY → app updates.
5. `deliver()` → frees Tom, status DELIVERED → app updates.
6. `cancel()` → status is DELIVERED → rejected with "too late". Final total still $18.00.
7. Notice every legal transition went through `setStatus`, which is the **single place** that notifies observers — add SMS/restaurant-dashboard observers and *nothing else changes*.

### Scaling notes (real Swiggy/DoorDash)

- **Batching.** One agent carries multiple nearby orders; assignment optimises routes, not just "first free".
- **Live location.** The track screen also streams the agent's GPS — more Observer events on a higher-frequency channel.
- **Restaurant SLAs.** Accept timeouts auto-cancel or reassign; prep-time predictions drive courier dispatch timing (don't send a courier too early).
- **Geospatial assignment.** Like Uber, real assignment uses a geo-index + ETA, swapped in as a richer `AssignStrategy`.
- **Payments & refunds.** Cancels before pickup refund automatically; integrate via the same Strategy idea as the e-commerce chapter.

---

# How this satisfies SOLID

- **S — Single Responsibility.** `Restaurant` holds the menu, `Order` owns the lifecycle, `FoodPlatform` orchestrates, `AssignStrategy` picks couriers, `CustomerApp` displays.
- **O — Open/Closed.** Add `NearestAgent` assignment or an `SmsTracker` observer without editing `Order`/`FoodPlatform`.
- **L — Liskov.** Any `AssignStrategy`/`OrderObserver` substitutes behind its interface.
- **I — Interface Segregation.** `OrderObserver` and `AssignStrategy` are one-method contracts.
- **D — Dependency Inversion.** `Order` notifies the `OrderObserver` abstraction; the platform assigns via `AssignStrategy`, not concrete classes.

---

# Interview Q&A bank

**Q1. How does the customer get live order updates?**
Observer. The order's `setStatus` broadcasts to all subscribers (customer app, SMS, restaurant dashboard).

**Q2. Why is assignment pluggable?**
Strategy. Start with first-free; swap to nearest/route-optimised without touching the order or platform.

**Q3. When can an agent be assigned?**
Only after the food is PREPARING — the state machine forbids dispatching a courier before there's food to carry.

**Q4. Why free the agent on deliver/cancel?**
So they re-enter the assignable pool. Otherwise couriers leak out of availability.

**Q5. How is this different from Uber?**
A third actor (restaurant) controls timing via accept/prepare, and orders can be **batched** per courier. The lifecycle is richer.

**Q6. How would you add an ETA/live-map?**
More Observer events: the agent emits location updates on a high-frequency stream the customer app subscribes to.

**Q7. A restaurant never accepts — what happens?**
An accept timeout auto-cancels or reassigns to another restaurant; model it as a timed transition out of PLACED.

---

# Pitfalls & curveballs

- **Dispatching a courier before food is ready.** Guard `assign` on PREPARING; sending too early wastes courier time.
- **Not freeing the agent.** Forgetting `free = true` drains the courier pool.
- **Putting notification logic in every method.** Funnel all transitions through one `setStatus` so observers fire consistently.
- **Letting cancels happen after pickup.** The food's gone — the state machine must forbid it.
- **Treating it like a two-party ride.** The restaurant's accept/prepare timing is essential and order-specific.

---

# Exercises

**Beginner**
1. Add a `Coupon`/discount to `placeOrder` (reuse the e-commerce Strategy idea).
2. Add an `SmsTracker` observer alongside `CustomerApp`.

**Intermediate**
3. Add a `NearestAgent` assignment strategy (agents get a `Location`).
4. Add a restaurant **accept timeout** that auto-cancels an order stuck in PLACED.

**Advanced**
5. Implement **batching**: one agent carries two orders from the same restaurant; track both lifecycles.
6. Stream simulated agent GPS updates to the customer between OUT_FOR_DELIVERY and DELIVERED.

---

# 📚 References / further reading
- DoorDash / Swiggy engineering blogs — dispatch, batching, and ETA prediction.
- *Design Patterns* (GoF) — Observer, State, Strategy, Composite.
- *Designing Data-Intensive Applications* (Kleppmann) — event streams for live tracking.

---

# ✅ Takeaways
- Food delivery is a **three-party State machine** broadcasting via **Observer** to the customer's track screen.
- Funnel every transition through one `setStatus` so adding observers is free.
- Courier selection is a **Strategy** (first-free → nearest → route-optimised).
- The **restaurant's accept/prepare timing** is what makes this richer than a ride; dispatch only after PREPARING.

➡ Next: [Tic-Tac-Toe](./17_Tic_Tac_Toe.md)
