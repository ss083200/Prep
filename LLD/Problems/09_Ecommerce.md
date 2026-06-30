# 🛒 Design an E-commerce Checkout (Amazon-style)

> **Goal:** model a shopping flow — browse products, add to a cart, apply a discount, place an order, pay, and track the order through shipping to delivery — while keeping stock honest and notifying the customer at each step.

This is the classic "design Amazon" interview prompt, but scoped to the part interviewers actually care about: **the cart → order → payment → fulfilment pipeline**. We will *not* build a recommendation engine or a search index here (those live in other chapters). We focus on the object model and the patterns that make it clean.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Product** | A thing you can buy. Has an id, a name, and a price. |
| **Cart** | A temporary basket of `(product, quantity)` lines. Not yet an order. |
| **Inventory** | The source of truth for *how many of each product exist*. |
| **Reserve** | Subtract stock so two customers can't buy the last item. |
| **Order** | A cart that has been *committed* — it now has a lifecycle (placed → paid → shipped …). |
| **Discount strategy** | A pluggable rule for *how much to subtract* from the subtotal. |
| **Payment strategy** | A pluggable *way to pay* (card, wallet, …). |
| **Observer** | Something that wants to be told when the order's status changes. |

If you remember one thing: **a Cart is mutable scratch space; an Order is an immutable-ish record with a state machine.** Mixing the two is the #1 beginner mistake.

---

# LEVEL 1 — Beginner: what are the nouns and verbs?

Start by listing nouns (→ classes) and verbs (→ methods). Reading the prompt out loud:

> "A customer adds **products** to a **cart**, applies a **discount**, **places** an **order**, **pays**, and the order is **shipped** and **delivered**. Stock must stay correct."

Nouns: Product, Cart, Order, Inventory, Discount, Payment, Customer.
Verbs: add, place, pay, ship, deliver, cancel, reserve.

The simplest possible mental model:

```mermaid
flowchart LR
    A[Browse products] --> B[Add to Cart]
    B --> C{Checkout}
    C --> D[Reserve stock]
    D --> E[Create Order]
    E --> F[Pay]
    F --> G[Ship]
    G --> H[Deliver]
```

**Reading the diagram.** Left to right is *time*. The customer browses, fills a cart, and hits checkout. Checkout does two jobs that beginners often forget to separate: **(1) reserve stock** so nobody else grabs the last item, and **(2) create the Order**. Only *after* an order exists do payment, shipping, and delivery happen. Each arrow is a one-way transition — you can't ship before you pay.

### Why split Cart and Order?

A **Cart** changes constantly (add, remove, change quantity). An **Order** is a snapshot: once placed, its line items and total are frozen, and it gains a *status* that marches forward. If you cram both into one class you end up with a "God object" that's editable *and* has a state machine — a guaranteed source of bugs ("why did the total change after the customer paid?!").

---

# LEVEL 2 — Intermediate: relationships, state machine, patterns

## Class relationships

```mermaid
classDiagram
    class Product { +string id; +string name; +double price }
    class Cart { +add(p, qty); +subtotal() }
    class Order { +place(); +pay(ps); +ship(); +deliver(); +cancel() }
    class Inventory { +reserve(id, n) bool }
    class Checkout { +placeOrder(cart, disc) Order }

    class DiscountStrategy { <<interface>> +apply(subtotal) double }
    class NoDiscount
    class PercentOff
    class PaymentStrategy { <<interface>> +pay(amount) bool }
    class CreditCard
    class Wallet
    class OrderObserver { <<interface>> +onStatus(id, status) }
    class EmailNotifier

    Cart o--> Product : holds lines of
    Checkout --> Inventory : reserves via
    Checkout ..> Order : creates
    Checkout ..> DiscountStrategy : uses
    Order ..> PaymentStrategy : pays via
    Order o--> OrderObserver : notifies
    DiscountStrategy <|.. NoDiscount
    DiscountStrategy <|.. PercentOff
    PaymentStrategy <|.. CreditCard
    PaymentStrategy <|.. Wallet
    OrderObserver <|.. EmailNotifier
```

**Reading the diagram.** Arrow legend: `<|..` = *implements an interface*, `o-->` = *owns / holds (has-a)*, `-->` = *uses/refers-to*, `..>` = *transient dependency (creates or operates-on)*.

- `Cart o--> Product`: the cart **holds** product lines (composition of items).
- `Checkout --> Inventory` and `Checkout ..> Order`: checkout **uses** inventory to reserve, and **creates** an Order — it doesn't keep the order, it hands it back.
- `Order ..> PaymentStrategy`: the order is *handed* a payment strategy at pay-time — it doesn't own one permanently. That's why payment is an argument to `pay()`, not a constructor field.
- `Order o--> OrderObserver`: the order keeps a list of observers and **pushes** status changes to them.
- The three interface families (`DiscountStrategy`, `PaymentStrategy`, `OrderObserver`) each have concrete implementations hanging off them — that's where the **Strategy** and **Observer** patterns live.

## The Order state machine

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PLACED : place()
    PLACED --> PAID : pay() ok
    PLACED --> PAYMENT_FAILED : pay() declined
    PAYMENT_FAILED --> PAID : retry pay() ok
    PAID --> SHIPPED : ship()
    SHIPPED --> DELIVERED : deliver()
    CREATED --> CANCELLED : cancel()
    PLACED --> CANCELLED : cancel()
    PAID --> CANCELLED : cancel() (refund)
    DELIVERED --> [*]
    CANCELLED --> [*]
```

**Reading the diagram.** Each box is a *status* the order can be in; each arrow is a legal transition triggered by a method. The key lessons interviewers probe:

- You **cannot** `ship()` before `pay()` — there is no arrow from `PLACED`/`CREATED` to `SHIPPED`.
- `cancel()` is allowed *early* (CREATED/PLACED/PAID) but **not** after SHIPPED/DELIVERED — notice there are no cancel arrows leaving those states.
- A failed payment doesn't kill the order; it parks in `PAYMENT_FAILED` and can retry. Modelling this explicitly beats a boolean `isPaid` flag.

Encoding "what transitions are legal" *in the state machine* (rather than scattered `if` checks) is exactly the **State pattern** intuition. In this chapter we keep the status as a string for readability, but Level-3 shows where a full State-object refactor would slot in.

## Which pattern solves which requirement?

| Requirement | Pattern | Why |
|-------------|---------|-----|
| "Support %-off, flat-off, BOGO, coupons…" | **Strategy** | Swap the pricing rule without touching Checkout. |
| "Pay by card, wallet, UPI, gift card…" | **Strategy** | Swap *how* we charge without touching Order. |
| "Email/SMS/push the customer on status change" | **Observer** | Order doesn't know *who* listens; it just broadcasts. |
| "Order moves placed→paid→shipped…" | **State** | Legal transitions live in one place. |
| "Build products/renditions/line items uniformly" | **Factory** (optional) | Centralise creation if construction gets complex. |

---

# LEVEL 3 — Advanced: a runnable implementation

The program below builds a cart, reserves stock, applies a 10%-off strategy, pays with a wallet, walks the order through its lifecycle, and then proves the inventory is honest by having a *second* customer fail to buy the now-sold-out monitor.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <unordered_map>
#include <iomanip>

// ---------- Domain ----------
struct Product { std::string id; std::string name; double price; };
struct CartItem { Product product; int qty; };

// ---------- Inventory (source of truth for stock) ----------
class Inventory {
    std::unordered_map<std::string,int> stock;
public:
    void set(const std::string& id, int n) { stock[id] = n; }
    int available(const std::string& id) const {
        auto it = stock.find(id); return it == stock.end() ? 0 : it->second;
    }
    bool reserve(const std::string& id, int n) {   // atomic-ish: check then subtract
        if (available(id) < n) return false;
        stock[id] -= n; return true;
    }
};

// ---------- Discount Strategy ----------
struct DiscountStrategy {
    virtual double apply(double subtotal) const = 0;
    virtual std::string name() const = 0;
    virtual ~DiscountStrategy() = default;
};
struct NoDiscount : DiscountStrategy {
    double apply(double s) const override { return s; }
    std::string name() const override { return "NoDiscount"; }
};
struct PercentOff : DiscountStrategy {
    double pct;
    explicit PercentOff(double p): pct(p) {}
    double apply(double s) const override { return s * (1.0 - pct/100.0); }
    std::string name() const override { return std::to_string((int)pct) + "% off"; }
};

// ---------- Payment Strategy ----------
struct PaymentStrategy {
    virtual bool pay(double amount) = 0;
    virtual std::string name() const = 0;
    virtual ~PaymentStrategy() = default;
};
struct CreditCard : PaymentStrategy {
    double limit;
    explicit CreditCard(double l): limit(l) {}
    bool pay(double amount) override {
        if (amount > limit) { std::cout << "  card declined (over limit)\n"; return false; }
        limit -= amount; return true;
    }
    std::string name() const override { return "CreditCard"; }
};
struct Wallet : PaymentStrategy {
    double balance;
    explicit Wallet(double b): balance(b) {}
    bool pay(double amount) override {
        if (amount > balance) { std::cout << "  wallet declined (insufficient)\n"; return false; }
        balance -= amount; return true;
    }
    std::string name() const override { return "Wallet"; }
};

// ---------- Observer ----------
struct OrderObserver {
    virtual void onStatus(const std::string& orderId, const std::string& status) = 0;
    virtual ~OrderObserver() = default;
};
struct EmailNotifier : OrderObserver {
    std::string to;
    explicit EmailNotifier(std::string t): to(std::move(t)) {}
    void onStatus(const std::string& orderId, const std::string& status) override {
        std::cout << "  \u2709 email to " << to << ": order " << orderId << " is now " << status << "\n";
    }
};

// ---------- Cart (mutable scratch space) ----------
class Cart {
    std::vector<CartItem> items;
public:
    void add(const Product& p, int qty) { items.push_back({p, qty}); }
    const std::vector<CartItem>& lines() const { return items; }
    double subtotal() const {
        double s = 0; for (auto& it : items) s += it.product.price * it.qty; return s;
    }
    bool empty() const { return items.empty(); }
};

// ---------- Order (state machine + observer broadcaster) ----------
class Order {
    std::string id;
    std::string status = "CREATED";
    std::vector<CartItem> items;
    double total = 0;
    std::vector<OrderObserver*> observers;
    void setStatus(const std::string& s) {            // single choke point for transitions
        status = s;
        for (auto* o : observers) o->onStatus(id, s);
    }
public:
    Order(std::string oid, std::vector<CartItem> its, double t)
        : id(std::move(oid)), items(std::move(its)), total(t) {}
    void subscribe(OrderObserver* o) { observers.push_back(o); }
    const std::string& state() const { return status; }
    double amount() const { return total; }

    void place()   { if (status=="CREATED") setStatus("PLACED"); }
    void pay(PaymentStrategy& ps) {
        if (status != "PLACED") { std::cout << "  can't pay (state=" << status << ")\n"; return; }
        if (ps.pay(total)) setStatus("PAID");
        else               setStatus("PAYMENT_FAILED");
    }
    void ship()    { if (status=="PAID") setStatus("SHIPPED");
                     else std::cout << "  can't ship (state=" << status << ")\n"; }
    void deliver() { if (status=="SHIPPED") setStatus("DELIVERED"); }
    void cancel()  {
        if (status=="DELIVERED" || status=="SHIPPED") {
            std::cout << "  too late to cancel (" << status << ")\n"; return;
        }
        setStatus("CANCELLED");
    }
};

// ---------- Checkout service (reserves stock, builds the Order) ----------
class Checkout {
    Inventory& inv;
    int counter = 1000;
public:
    explicit Checkout(Inventory& i): inv(i) {}
    std::unique_ptr<Order> placeOrder(Cart& cart, const DiscountStrategy& disc) {
        for (auto& line : cart.lines())
            if (!inv.reserve(line.product.id, line.qty)) {
                std::cout << "  out of stock: " << line.product.name << "\n";
                return nullptr;
            }
        double total = disc.apply(cart.subtotal());
        std::cout << std::fixed << std::setprecision(2);
        std::cout << "Order built: subtotal=" << cart.subtotal()
                  << ", discount=" << disc.name() << ", total=" << total << "\n";
        return std::make_unique<Order>("ORD-" + std::to_string(++counter), cart.lines(), total);
    }
};

int main() {
    Inventory inv;
    inv.set("P1", 5);   // Keyboard: 5 in stock
    inv.set("P2", 1);   // Monitor: only 1 left!

    Product keyboard{"P1", "Mechanical Keyboard", 80.0};
    Product monitor {"P2", "27\" Monitor",        300.0};

    Cart cart;
    cart.add(keyboard, 2);   // 2 x 80 = 160
    cart.add(monitor, 1);    // 1 x 300 = 300  -> subtotal 460

    Checkout checkout(inv);
    PercentOff tenOff(10);
    auto order = checkout.placeOrder(cart, tenOff);

    EmailNotifier email("ava@example.com");
    order->subscribe(&email);

    order->place();
    Wallet wallet(500.0);
    order->pay(wallet);
    order->ship();
    order->deliver();
    order->cancel();   // too late -> rejected

    std::cout << "Final state: " << order->state() << "\n";

    // Second customer tries to buy the (now sold-out) monitor
    Cart cart2;
    cart2.add(monitor, 1);
    auto order2 = checkout.placeOrder(cart2, NoDiscount());
    std::cout << "Second order placed? " << (order2 ? "yes" : "no") << "\n";
}
```

**Output:**

```
Order built: subtotal=460.00, discount=10% off, total=414.00
  ✉ email to ava@example.com: order ORD-1001 is now PLACED
  ✉ email to ava@example.com: order ORD-1001 is now PAID
  ✉ email to ava@example.com: order ORD-1001 is now SHIPPED
  ✉ email to ava@example.com: order ORD-1001 is now DELIVERED
  too late to cancel (DELIVERED)
Final state: DELIVERED
  out of stock: 27" Monitor
Second order placed? no
```

### Dry run — follow the bytes

1. Inventory seeded: P1=5, P2=1.
2. Cart = `[(Keyboard×2), (Monitor×1)]`. Subtotal = `2×80 + 1×300 = 460`.
3. `placeOrder` reserves: P1 5→3 ✅, P2 1→0 ✅. Discount `10% off` → `460 × 0.9 = 414.00`. Order `ORD-1001` created.
4. `place()`: CREATED→PLACED, email fires.
5. `pay(wallet)`: wallet has 500 ≥ 414, charge succeeds → PLACED→PAID, email fires.
6. `ship()`: PAID→SHIPPED, email. `deliver()`: SHIPPED→DELIVERED, email.
7. `cancel()`: status is DELIVERED → rejected with "too late".
8. Second customer reserves P2, but P2 is now **0** → `reserve` returns false → `placeOrder` returns `nullptr` → "Second order placed? no". **Inventory stayed honest.**

### Where does the State *pattern* slot in?

Right now `Order` uses a string + `if` guards. For a handful of states that's fine and *readable*. The moment you have a dozen states, each with rich behaviour (e.g. `SHIPPED` knows how to compute an ETA, `PAID` knows how to issue a refund), promote each status to a `OrderState` subclass with `place()/pay()/ship()` methods — exactly like the Spotify player or the Vending machine in this folder. Same trick: define cross-constructing state methods **out of line** to dodge the incomplete-type trap.

### Scaling notes (what changes at Amazon scale)

- **Concurrency on stock.** `reserve` is "check then subtract" — two threads can both pass the check. Real systems use an atomic DB decrement (`UPDATE … SET qty = qty - n WHERE id = ? AND qty >= n`) and treat *0 rows affected* as "out of stock".
- **Idempotent payments.** Network retries can double-charge. Attach an **idempotency key** to each pay attempt; the payment gateway dedupes.
- **Saga / outbox.** Reserve-stock → charge-card → create-shipment spans services. If charge fails after reserve, you must *release* the reservation. This is the **Saga** pattern (compensating transactions).
- **Eventual consistency for notifications.** Don't email inside the DB transaction; write an event to an **outbox** table and let a worker deliver it.

---

# How this satisfies SOLID

- **S — Single Responsibility.** `Cart` totals items, `Inventory` guards stock, `Checkout` assembles orders, `Order` owns the lifecycle, each `Strategy` owns one rule. No class does two jobs.
- **O — Open/Closed.** Add `BuyOneGetOne` or `UpiPayment` by writing a new strategy class — `Checkout` and `Order` never change.
- **L — Liskov.** Any `DiscountStrategy` or `PaymentStrategy` is substitutable; `Checkout`/`Order` only rely on the interface contract.
- **I — Interface Segregation.** `DiscountStrategy`, `PaymentStrategy`, and `OrderObserver` are three small, focused interfaces — a class implements only what it needs.
- **D — Dependency Inversion.** `Order` depends on the *abstraction* `PaymentStrategy`, not on `CreditCard`. High-level policy doesn't know low-level details.

---

# Interview Q&A bank

**Q1. Why separate Cart from Order?**
A cart is mutable scratch space; an order is a frozen record with a state machine. Merging them makes the total mutable after payment — a bug magnet.

**Q2. How do you prevent overselling the last item?**
Reserve stock at checkout with an atomic decrement (`… WHERE qty >= n`). If 0 rows change, it's out of stock. The in-memory `reserve` here is the single-threaded analogue.

**Q3. Where do discounts and payment methods live, and why?**
Each is a Strategy. New rules = new classes, so `Checkout`/`Order` stay closed for modification (Open/Closed).

**Q4. How does the customer get notified?**
Observer. `Order.setStatus` broadcasts to all subscribed `OrderObserver`s (email, SMS, push). The order doesn't know who listens.

**Q5. How do you make payment idempotent?**
Send an idempotency key per attempt; the gateway returns the original result on retries instead of charging twice.

**Q6. A charge succeeds but creating the shipment fails — now what?**
Saga pattern: run a compensating action (refund + release reservation). Never leave money taken with no order.

**Q7. Why is `pay()` taking the strategy as an argument instead of storing it?**
Because the payment method is chosen *at checkout time* and can differ per attempt (retry with a different card). It's a transient dependency (`..>`), not ownership.

**Q8. How would you add coupon stacking (10% off *then* ₹50 off)?**
Compose strategies: a `CompositeDiscount` that applies a list of strategies in order — the **Composite/Decorator** idea.

---

# Pitfalls & curveballs

- **Floating-point money.** `double` rounds badly (0.1 + 0.2 ≠ 0.3). Real systems store **integer cents** or a decimal type. We used `double` for brevity.
- **Reserving after building the order.** Always reserve *before* you tell the customer "order placed". The code reserves inside `placeOrder` and returns `nullptr` on failure.
- **Emailing inside a transaction.** Side effects (email) belong *after* commit, via an outbox — otherwise a rollback sends a lie.
- **Cancel-after-ship.** The state machine forbids it; don't rely on UI to hide the button.
- **God Order object.** Resist adding search, recommendations, and reviews to `Order`. Keep it about *fulfilment*.

---

# Exercises

**Beginner**
1. Add a `FlatOff` discount (subtract a fixed amount, clamped at 0).
2. Add a `remove(productId)` method to `Cart`.

**Intermediate**
3. Add a `CompositeDiscount` that applies a *list* of discounts in sequence (coupon stacking).
4. Promote `Order`'s status string to a real `OrderState` class hierarchy (State pattern). Remember out-of-line definitions for cross-constructing states.

**Advanced**
5. Make `reserve` thread-safe and simulate two threads racing for the last monitor; prove exactly one wins.
6. Add a `cancel()` *after* PAID that triggers a `Refund` through the same `PaymentStrategy` interface, and emits a `REFUNDED` status.

---

# 📚 References / further reading
- *Design Patterns* (GoF) — Strategy, State, Observer, Composite.
- *Patterns of Enterprise Application Architecture* (Fowler) — Money type, Domain Model, Service Layer.
- *Designing Data-Intensive Applications* (Kleppmann) — idempotency, sagas, eventual consistency.

---

# ✅ Takeaways
- **Cart = mutable basket, Order = frozen record + state machine.** Keep them apart.
- **Strategy** for pricing and payment; **Observer** for status notifications; **State** for the lifecycle.
- **Reserve stock atomically**; treat "0 rows affected" as out-of-stock.
- At scale, the hard parts are **concurrency, idempotency, and sagas** — not the class diagram.

➡ Next: [Twitter / X — news feed & fan-out](./10_Twitter.md)
