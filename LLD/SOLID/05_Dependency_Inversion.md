# Dependency Inversion Principle (DIP) — Depend on Abstractions

> **Goal:** Decouple high-level policy from low-level details by inverting who depends on whom. DIP is what makes code testable, swappable, and mockable — and it's the backbone of dependency injection.

---

## 0. What Is This & Why Should You Care?

**Definition:** *(1)* High-level modules should not depend on low-level modules; both depend on **abstractions**. *(2)* Abstractions should not depend on details; details depend on abstractions.

**🔑 Hook:** *"Plug into the socket, not the wire."* Your laptop depends on the socket interface, not on a specific power plant.

**Why:** Without DIP, business logic is hardwired to MySQL/Stripe/SMTP. You can't test without them, can't swap them. With DIP, swap implementations freely; mock in tests.

---

## 1. The Smell — Direct Dependency

```cpp
// ❌ OrderService glued to a concrete gateway
class StripeGateway { public: void pay(int amt){} };
class OrderService {
    StripeGateway gw;                       // hardwired; can't swap or mock
public: void checkout(){ gw.pay(100); }
};
```

## 2. The Fix — Invert via Interface

```cpp
struct IPaymentGateway { virtual void pay(int)=0; virtual ~IPaymentGateway()=default; };
class StripeGateway : public IPaymentGateway { public: void pay(int){} };
class PaypalGateway : public IPaymentGateway { public: void pay(int){} };

class OrderService {
    IPaymentGateway& gw;                    // depends on abstraction
public: OrderService(IPaymentGateway& g):gw(g){}   // injected
    void checkout(){ gw.pay(100); }
};
```

```mermaid
flowchart TD
    subgraph Before
      OS1[OrderService] --> ST1[StripeGateway]
    end
    subgraph After
      OS2[OrderService] --> I[IPaymentGateway]
      ST2[Stripe] -.implements.-> I
      PP[Paypal] -.implements.-> I
    end
```
**Reading the diagram.** Compare the two boxed scenes and watch the **arrow direction**. *Before*: `OrderService --> StripeGateway` — the high-level policy points straight at a low-level concrete class, so it's welded to Stripe. *After*: `OrderService --> IPaymentGateway`, and the concretes (`Stripe`, `Paypal`) point **up** at that same interface via dashed `-.implements.->` arrows. The high-level arrow now stops at an *abstraction*, and the details depend on the abstraction too — that reversal (details depending on the interface instead of the other way round) is literally why it's called dependency *inversion*. Read the converging dashed arrows as "any gateway is swappable," which is what makes the service testable with a fake.

Arrow flips: details now point at the abstraction. Swap Stripe↔Paypal↔MockGateway in one line. Tests inject a fake.

## 3. DIP vs DI vs IoC
- **DIP** = principle (depend on abstractions).
- **DI** = technique (pass dependencies in via constructor).
- **IoC** = framework hands you dependencies (Spring, etc.).

## 4. Interview Questions
1. Make `EmailService{ new SmtpSender() }` testable. *(Inject ISender.)*
2. Difference between DIP and dependency injection? *(Principle vs mechanism.)*

## ✅ Takeaways
- High+low level both depend on interfaces. Inject implementations.
- Enables testing, swapping, mocking — backbone of clean architecture.

➡ Back to [SOLID overview](./README.md)
